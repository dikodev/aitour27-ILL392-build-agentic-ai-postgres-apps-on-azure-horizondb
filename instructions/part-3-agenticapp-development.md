# Part 3: Build and run the legal research agent

In this exercise, you will build the agent one tool at a time. You will test each new tool and compare the agent's answers. Then you will add memory, use the chat interface, and test how the app recovers from a database failover.

## Before you begin

1. Complete **Part 2**. Check that the pipeline validation passed, the citation graph loaded, and both search indexes are ready.
1. In the VS Code **Explorer**, open **code** > **2-app-development.ipynb**. Select the lab **Python 3.11.9** kernel (the environment that runs notebook code).
1. Keep this guide open beside the notebook. Find cells by labels such as **Task 1 Cell 1**. Cell numbering starts at 1 within each task.

    > [!IMPORTANT]
    > Run the named cells in task order. Wait for each cell to finish and check its output before running the next cell. Do not use **Run All**: the memory exercise requires several messages, and the chat interface must stay running during the failover test.

## Task 1: Check dependencies and load the agent configuration

You will check that Python can load the required libraries, then load the app's chat and database settings. This helps you find missing packages or incorrect connection settings before running the agent.

1. Run **Task 1 Cell 1**, which starts with **from pathlib import Path**, before running the cells that import the app's libraries.

    > [!NOTE]
    > If you are prompted to select a Python interpreter, choose the lab's **Python 3.11.9** interpreter.

1. Check that the output says **Dependency preflight passed.** If the check fails, run the printed repair command in the VS Code terminal, **restart the notebook kernel**, and rerun Task 1 Cell 1.
1. Run **Task 1 Cell 2**, which starts with **import os**, to load the app's libraries.
1. Run **Task 1 Cell 3**, which starts with **env_path = requirements_path.with_name(".env")**, to load the connection settings.
1. Check that the chat deployment matches your lab. The semantic sink (the table containing chunks and embeddings) must be **public.case_opinion_chunks**. The registered model names (aliases) must be **lab-embedding** and **lab-chat**.

    > [!NOTE]
    > Microsoft Agent Framework manages the conversation and tool calls in Python. Embeddings and fact extraction run inside HorizonDB using the registered model aliases. The app loads its chat settings separately from **src/.env**; this settings file is separate from the notebook in **code**.

## Task 2: Test keyword search and build your first agent

You will create a keyword-search tool, test it directly, and add it to an agent. Then you will compare the search results with the agent's answer.

1. Run **Task 2 Cell 1**, which contains **def keyword_case_search(**. Read its `@tool` description. It tells the agent to search using legal doctrine names or distinctive terms.
1. Run **Task 2 Cell 2** to test keyword search directly. Find the case IDs, opinion snippets (short extracts), and **score=** values in the returned rows.
1. Run **Task 2 Cell 3** to create the one-tool agent and ask it the supplied question.
1. Check that **keyword_case_search was called** appears in the trace (the output showing tool calls). Read the agent's answer and compare its named cases with the search results from Task 2 Cell 2.

    > [!NOTE]
    > BM25 ranks keyword matches in full opinions. In these results, lower scores mean stronger matches. The direct test checks the search tool itself. The agent test shows how the model chooses search inputs and uses the results to write an answer.

## Task 3: Add semantic search and compare hybrid results

You will add semantic search, which finds cases with similar meaning even when their wording differs. You will compare keyword and semantic results before letting an agent use both tools.

1. Run **Task 3 Cell 1**, which starts with **VALID_COURT_LEVELS =**, to define **semantic_case_search**.
1. Find its required inputs: **court_level** and **min_year**. The values **Both** and **1900** allow a broad search while still using the filters.
1. Run **Task 3 Cell 2** to call keyword and semantic search directly and combine their case IDs.
1. Compare the keyword and semantic ID lists. Find one case that appears in both lists and, if present, one case found by only one method.
1. Review the **distance=** values in the semantic results and check that **advanced_filtering=ON** appears in the trace.
1. Run **Task 3 Cell 3** to create and run the two-tool agent.
1. Check that the trace shows calls to both search tools. Compare the answer with the one-tool answer from Task 2. Identify any additional evidence from semantic search.

    > [!NOTE]
    > DiskANN searches chunk embeddings and keeps each case's best matching chunk. Keyword and semantic search can find different cases. The next task uses their combined case IDs to find related cases in the citation graph.

## Task 4: Expand the candidates through the citation graph

You will add graph search to find related precedents (earlier court decisions). This finds cases linked by citations, not just similar wording.

1. Run **Task 4 Cell 1**, which contains **def precedent_graph_search(**.
1. Read the tool's input description. It expects the combined case IDs from keyword and semantic search.
1. Run **Task 4 Cell 2** to test the three search tools together.
1. Compare **Input ids** with **RELATED_CASE_IDS**. Check that the graph search finds related cases rather than only returning the input cases.
1. Review the path counts (the number of citation paths) and result order. **Washington Supreme Court** cases receive a score boost of 2.
1. Run **Task 4 Cell 3** to create and run the three-tool agent.
1. Check that calls to all three tools appear in the trace. Compare the cases cited in the answer with the graph-search results and the two-tool answer from Task 3.

    > [!NOTE]
    > Apache AGE follows **REF** citation links up to two steps in either direction: cases that cite a case, and cases it cites. Path counts and the court-level score boost help rank the results. Case IDs link the results to full source opinions in **public.cases**.

## Task 5: Extract legal facts before composing the answer

You will add a tool that reads full opinions and extracts legal facts. The agent will use these facts to write a draft brief (a legal research summary), rather than relying only on short search snippets.

1. Run **Task 5 Cell 1**, which contains **def case_analyst_extract(**.
1. Find the extraction fields: **holding** (the court's legal ruling), **issues** (legal questions), **statutes_cited** (laws cited), and **disposition** (the case outcome). The input case IDs should come from the graph tool's **RELATED_CASE_IDS** output.
1. Run **Task 5 Cell 2** to create and run the four-tool agent.
1. Check that the trace includes calls to the three search tools and **case_analyst_extract was called**, followed by **extracted_case=** lines.
1. Read any extraction errors before accepting the answer. A missing or failed extraction does not mean the case has no relevant ruling.
1. Compare the answer with Task 4. Find a ruling, legal question, or law now discussed in more detail.

    > [!NOTE]
    > **azure_ai.extract** reads full opinions inside HorizonDB using **lab-chat**. It adds legal facts to the graph-search results. These facts are model-generated, so you still need to check them against the source opinions.

## Task 6: Retrieve and inspect weather evidence

You will create a tool that gets weather data from an external API and test it before adding it to the agent. This helps you find connection or data-reading errors separately from the agent's decisions.

1. Run **Task 6 Cell 1**, which contains **def get_weather_evidence(**.
1. Find its required inputs: latitude, longitude, and start date. The end date is optional.
1. Run **Task 6 Cell 2** to test the weather tool directly, using Seattle coordinates and the supplied January 2023 date range.
1. Review **WEATHER_EVIDENCE_JSON**, the structured weather output. Find its date range, daily records, total precipitation, and number of days with rain. Check that the totals agree with the daily values.
1. If the tool returns an error instead of JSON, read the message and check that the VM can reach **archive-api.open-meteo.com** before continuing.

    > [!NOTE]
    > Unlike the database tools, this tool calls Open-Meteo's public archive API. Its description tells the agent to use it for weather-related questions, not every legal question.

## Task 7: Run the complete five-tool agent

You will give a Seattle flooding scenario to an agent with all five tools. It will combine court cases, extracted legal facts, and rainfall evidence into one draft brief.

1. Find **Task 7 Cell 1**, which starts with **client = OpenAIChatClient(**.
1. Check that **tools=[...]** lists all five functions defined in Tasks 2 through 6.
1. Read the supplied **user_query**: a client's Seattle property floods after the city changed road drainage in **February 2024**. Leave it unchanged for this run.
1. Run **Task 7 Cell 1** once. Wait for the tool trace and the final answer marked **// Agent Response: //**.
1. Check that all five tools were called, semantic search reports **advanced_filtering=ON**, and extraction reports **extracted_case=** lines.
1. Check that the weather tool uses Seattle coordinates, approximately **47.6062, -122.3321**, and February 2024 dates. These differ from the direct test in Task 6.
1. If a tool fails or is not called, read any error and review the tool description and agent instructions. Do not treat the answer as a completed five-tool result until the issue is resolved.

    > [!NOTE]
    > Agent Framework runs the tools requested by the model. The expected flow is keyword and semantic search, combined case IDs, citation-graph search, and legal fact extraction. Weather evidence supports the analysis of the flooding scenario.

## Task 8: Check the brief against the evidence

You will check the answer against the tool outputs. A well-written answer is not enough: the brief must use actual weather evidence from the fifth tool.

1. Check that the trace includes calls to all five tools and that no extraction or weather errors remain unresolved.
1. Check that the response names cases and discusses holdings, issues, and dispositions. Statutes should appear when the extracted evidence provides them.
1. Compare the brief with the four-tool answer from Task 5. Check that its rainfall totals and dates match the weather output.
1. Find one claim that still needs checking against a full opinion or external evidence. Share it with the facilitator or record it for follow-up.

    > [!IMPORTANT]
    > This is a research demonstration, not legal advice. A tool-call trace shows that a tool ran, not that the answer is correct. Check cited sources and model-generated claims before relying on them.

## Task 9: Add memory and test recall across turns

You will use Mem0 to store client facts in HorizonDB and recall them in later messages (turns). This lets the agent use earlier facts without you repeating them.

1. Find **Task 9 Cell 1**. Keep only one supplied **user_query** block active (uncommented) at a time. Lines starting with **#** are comments and do not run.
1. Run **Task 9 Cell 1** with the first block, which introduces the client facts. Review the memories retrieved from storage and the new memories extracted from the message.
1. Comment out the first block by adding `#` to its lines. Uncomment the second by removing its leading **#** markers, then rerun Task 9 Cell 1. Check that the first message's facts appear in retrieved memory.
1. Repeat with the third block, the follow-up message, leaving only that block active. Check that the answer uses facts or legal context from the previous message.
1. Repeat with the fourth block, the recall test, leaving only that block active. Check that the agent recalls the neighborhood and storm month without you repeating them.

    > [!NOTE]
    > Mem0 uses pgvector in HorizonDB to store and retrieve facts for a specific user ID. Stored facts may appear on the first turn if that lab user has run the exercise before.

## Task 10: Use the chat interface with memory

You will start the Gradio chat interface and have a short conversation in the browser. You will see tool calls and stored memories alongside the agent's answer.

1. After Task 9 Cell 1 succeeds, run **Task 10 Cell 1** to start Gradio. Wait for **Running on local URL: http://127.0.0.1:7860**.
1. Open `http://localhost:7860` in a new tab in the VM browser. Send the flooding scenario and review the **Tool Trace** and **Long-term Memory** panels.
1. Send a follow-up without repeating the location or storm date. Check that the agent recalls them. Use this prompt:

    `Can you provide an update on the flooding situation?`
1. Leave the app running for Task 11.

    > [!NOTE]
    > The interface uses the memory client created in Task 9 Cell 1, but has its own user ID. Its memories are separate from the notebook conversation. Rerunning Task 10 Cell 1 clears the chat interface user's memories.

## Task 11: Observe the app during a lab database failover

You will trigger a database failover (a switch to the standby server) on your assigned lab instance. Then you will check that the app reconnects and can still retrieve stored client memories.

1. Keep Gradio running and send a message to check that the app works before failover. Perform this test only on your assigned lab HorizonDB instance, not a shared or production database.
1. Open `https://portal.azure.com` in a new browser tab. Open your lab HorizonDB resource and select **Settings** > **High Availability**.
1. Select **Failover** and confirm **Fail over**.
1. Send another message and check the notebook output for Mem0 retry messages. A message sent during the interruption can fail. Read any tool or connection error before continuing.
1. After failover completes, send a follow-up and check that stored memories are retrieved again.
1. Shut down the notebook kernel when finished with the app.

    > [!NOTE]
    > Failover interrupts existing connections. The lab tools open a new connection for each call. Mem0 uses a helper that retries temporary connection failures. This demonstrates recovery, but is not a complete retry policy for production use.

## Next Steps

> Congratulations! You have completed all the lab exercises and reached the end of the lab.
