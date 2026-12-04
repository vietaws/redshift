# Agentic AI: Amazon Bedrock & Kiro

1. A Bedrock model, enabling you to use LLMs (Large Language Models) from simple SQL commands.
2. Use Kiro, in natural language, to interact with your AWS environment.

## Integarting Redshift & Bedrock

### Data Prep

We are using sample dataset for `patients` which has their medical condition and the medication they are taking. The goal is to provide personlized diet plan for each patient based on their medical condition.

The data set consists of the following attributes.

1. pid (numeric)
2. pname
3. condition
4. medication

```sql

CREATE TABLE patientsinfo (
pid integer ENCODE az64,
pname varchar(100),
condition character varying(100) ENCODE lzo,
medication character varying(100) ENCODE lzo
);

COPY patientsinfo FROM 's3://redshift-immersionday-labs/data/sample_patientsinfo.csv' IAM_ROLE DEFAULT csv DELIMITER ',' IGNOREHEADER 1 REGION 'us-west-2';
```

## Prompt syntax

```sql
-- get data points
SELECT
pname,
listagg(distinct condition,',') within group (order by pid) over (partition by pid) as conditions,
listagg(distinct medication,',') within group (order by pid) over (partition by pid) as medications
FROM patientsinfo;

-- prompt generate
SELECT
pname || ' has ' || conditions || ' taking ' || medications as patient_prompt
FROM (
    SELECT pname, 
    listagg(distinct condition,',') within group (order by pid) over (partition by pid) as conditions,
    listagg(distinct medication,',') within group (order by pid) over (partition by pid) as medications
    FROM patientsinfo) 
GROUP BY 1;

-- Create a materialized view with the preceding SQL query as the definition. This step isn’t mandatory; you’re creating the table for readability. Note that you might see a message indicating that materialized views with column aliases won’t be incrementally refreshed. You can safely ignore this message for the purpose of this illustration.

CREATE MATERIALIZED VIEW mv_prompts AUTO REFRESH YES
AS
(
SELECT pid,
pname || ' has ' || conditions || ' taking ' || medications as patient_prompt
FROM (
SELECT pname, pid,
listagg(distinct condition,',') within group (order by pid) over (partition by pid) as conditions,
listagg(distinct medication,',') within group (order by pid) over (partition by pid) as medications
FROM patientsinfo)
GROUP BY 1,2
);

-- Verify prompts

SELECT * FROM mv_prompts limit 5;
```

## LLM Model on Bedrock

```bash
aws bedrock list-foundation-models --by-provider anthropic --region us-west-2 | grep modelId

aws bedrock list-inference-profiles \
  --query "inferenceProfileSummaries[?contains(inferenceProfileId, 'amazon')].[inferenceProfileName, inferenceProfileId]" \
  --output table

# Example: us.anthropic.claude-sonnet-5-5

aws bedrock list-inference-profiles \
  --query "inferenceProfileSummaries[?contains(inferenceProfileId, 'amazon')].[inferenceProfileName, inferenceProfileId]" \
  --output table
```

Run the following SQL to create an external model  referencing the anthropic.claude-vX.Y model on Amazon Bedrock. See Amazon Bedrock model IDs  for how to find the model ID.

```sql
CREATE EXTERNAL MODEL patient_recommendations
FUNCTION patient_recommendations_func
IAM_ROLE DEFAULT
MODEL_TYPE BEDROCK
SETTINGS (
    MODEL_ID 'global.amazon.ergo-1.0',
    PROMPT 'Generate personalized diet plan for following patient:');


-- Send the prompt and generate a personalized patient diet plan:

SELECT patient_recommendations_func(patient_prompt) 
FROM mv_prompts limit 2;


```

# Kiro

```bash
vi  ~/.kiro/settings/mcp.json
{
  "mcpServers": {
    "aws-mcp": {
      "command": "uvx",
      "args": [
        "mcp-proxy-for-aws==1.6.4",
        "https://aws-mcp.us-east-1.api.aws/mcp",
        "--metadata",
        "AWS_REGION=$REGION"
      ],
      "env": {},
      "timeout": 100000
    },
    "awslabs.redshift-mcp-server": {
      "command": "uvx",
      "args": [
        "awslabs.redshift-mcp-server@latest"
      ],
      "env": {
        "AWS_REGION": "$REGION",
        "FASTMCP_LOG_LEVEL": "INFO"
      },
      "disabled": false
    }
  }
}
```

Kiro Permission
```bash
# edit ~/.kiro/settings/permissions.yaml

rules:
  - capability: shell
    match: ["which *", "shell *", "mkdir *", "cat *", "curl *", "head *", "ls *", "rm *", "rmdir *", "uvx *", "kiro-cli *"]
    effect: allow
```