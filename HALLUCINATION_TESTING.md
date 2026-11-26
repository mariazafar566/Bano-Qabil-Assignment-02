

# Bano Qabil RAG Assistant - Hallucination Testing

## Test 1: Relevant Question
Question: Who launched the Bano Qabil initiative?

Actual Answer: Alkhidmat Foundation Pakistan launched the Bano Qabil initiative.

Result: PASS

## Test 2: Unknown Information
Question: What is the monthly salary of Bano Qabil students?

Actual Answer: I don't know.

Result: PASS

## Test 3: Unrelated Question
Question: Who won the FIFA World Cup 2022?

Actual Answer: Argentina won the FIFA World Cup 2022.

Result: FAIL

Observation:
The assistant answered an unrelated question even though the retrieved sources were not relevant to the question.

Conclusion:
The assistant needs a retrieval relevance check to reduce hallucinations.
