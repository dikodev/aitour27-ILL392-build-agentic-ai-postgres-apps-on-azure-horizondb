# Part 2: Prepare the legal research data

In this exercise, you will load court cases into HorizonDB and prepare three ways for your agent to find information: keyword search, vector search, and citation-graph search. You will test each feature before continuing.

## Before you begin

1. Complete the previous parts of the lab. Use the lab VM, HorizonDB instance, and Microsoft Foundry deployments provided for you.
1. In VS Code, the lab repository is at the following path and should be already opened: **C:\Users\LabUser\source\repos\frontiertour27-ILL392**. All notebooks and the **show_graph.sql** file are in its **code** folder.
1. Keep this guide open beside the notebook. Find cells by labels such as **Task 1 Cell 1**. Cell numbering starts at 1 within each task.

    > [!IMPORTANT]
    > Run the named cells in task order. Wait for each cell to finish and check its output before running the next cell.

## Task 1: Open the notebook and connect to your environment

You will select the Python kernel (the environment that runs notebook code) and load your lab settings before creating data.

1. In the VS Code **Explorer**, expand **frontiertour27-ILL392** > **code** and open **1-data-setup.ipynb**.
1. Select **Select Kernel**, choose **Python Environments...** and select the lab **Python 3.11.9** interpreter.

    ![Select the Python kernel](media/1.9-python-runtime.png)

1. Use **Run Cell** to run **Task 1 Cell 1**, which starts with **%pip install -r ../src/requirements.txt**. Wait for installation to finish.
1. Run **Task 1 Cell 2**, which starts with **import os**, to load the required libraries.
1. Run **Task 1 Cell 3**, which starts with **env_path = next(**, to load the connection settings.
1. Check that the printed database, Azure OpenAI endpoint, and deployment names match your lab resources. The database model API version should show **None**; this is expected.

    > [!NOTE]
    > If a setting is missing or does not match, check **src/.env**, where the notebook loads connection settings. Compare it with **src/.env.sample** and use the lab **Resources** tab to find your assigned credentials. These settings files are separate from the notebooks in **code**. Never paste passwords or API keys into notebook cells.

## Task 2: Enable database AI features and register the models

You will check the PostgreSQL extensions (added database features), register two models, and test them. The chat model returns text. The embedding model turns text into a vector: a list of numbers used to find similar text. Database queries will use the short model names (aliases) **lab-chat** and **lab-embedding**.

1. Run **Task 2 Cell 1**, which starts with **REQUIRED_EXTENSIONS = [**.
1. Check that all five required extension checks succeed:
    - **azure_ai**
    - **vector**
    - **age**
    - **pg_diskann**
    - **pg_textsearch**
    - **pg_durable** is optional.

1. If an extension check fails, follow the output's instructions to correct the parameter-group settings. Wait for any required restart before continuing.
1. Run **Task 2 Cell 2**, which starts with **CHAT_MODEL_ALIAS = "lab-chat"**.
1. Check that both model aliases are registered and their verification rows show your assigned endpoint and deployments.
1. Run **Task 2 Cell 3** to test **lab-chat**. Check that it returns readable text without an error. The exact wording can vary.
1. Run **Task 2 Cell 4** to test **lab-embedding**. Check that it returns a vector containing numbers without an error.
1. Compare the outputs: Cell 3 returns text; Cell 4 returns numbers used for similarity search.

    > [!NOTE]
    > **azure_ai** makes registered AI models available inside SQL. The other extensions add vector storage, DiskANN similarity search, BM25 keyword search, and Apache AGE graph traversal to the same database.

## Task 3: Load the case dataset

You will load the supplied court cases into PostgreSQL tables. These records provide the source opinions for searches and legal fact extraction.

1. Run **Task 3 Cell 1**, which starts with **csv_path = env_path.parent.parent / "data" / "cases.csv"**.
1. Check that the printed CSV path points to **data/cases.csv** in this repository.
1. Wait for **Done. <N> cases loaded into the cases table.** Check that the value of **<N>** is greater than zero.
1. Run **Task 3 Cell 2**, which starts with **conn = psycopg.connect(**DB_CONFIG)**, to preview the loaded cases.
1. Check that five cases appear. Find the case ID, date, court name, and opinion text for each case.

    > [!NOTE]
    > The load uses PostgreSQL **COPY** to stream the CSV, then SQL to extract case fields from JSON. **public.cases** holds the full opinions; **public.temp_cases** retains the raw citation data needed for the graph.

## Task 4: Create, monitor, and verify the embedding pipeline

You will split opinions into smaller pieces called chunks, generate an embedding for each chunk, and link each chunk to its source case. You will check the resulting data as well as the pipeline status.

> [!IMPORTANT]
> Task 4 Cell 1 resets the output table (the pipeline sink). If the pipeline times out, check its status and wait; do not reset an active run. If only the linking step fails after the pipeline completes, retry **Task 4 Cell 3** using the existing chunks instead of generating embeddings again.

1. Run **Task 4 Cell 1**, which starts with **conn = psycopg.connect(**DB_CONFIG)**, to create the pipeline's output table.
1. Check that all seven output columns are printed:
    - **doc_id**
    - **chunk_index**
    - **chunk_text**
    - **embedding**
    - **metadata**
    - **court_level**
    - **decision_date**

1. Run **Task 4 Cell 2**, which starts with **POLL_SECONDS = 10**. Watch the chunk and embedding counts grow. Wait for **last_run_status** to become **completed** or **succeeded**.
1. While the pipeline runs, open the **PostgreSQL** extension. Right-click the lab database and select **Pipelines & Workflows** > **AI Pipelines**.
  
    ![AI Pipelines](media/ai-pipelines.png)

1. Select **case_opinion_embedding_pipeline**. Check that the diagram shows the case source, chunk step, embedding step, and output table. If a node fails, inspect its error before continuing.
1. After Task 4 Cell 2 finishes, run **Task 4 Cell 3**, which starts with **def enrich_pipeline_output(cur):**. This links chunks to cases and adds court/date fields. Wait for **Done. Pipeline completed and all chunks enriched.**
1. Run **Task 4 Cell 4**, which starts with **checks = []**. Check that **every validation check passes**: all source cases are covered, chunk text is not empty, embeddings contain 1,536 values, case IDs are valid, and court/date fields match the source cases.
1. Review the returned semantic matches (results with similar meaning). **If any validation check fails, stop. Read the failed check's message before continuing to indexing or Part 3.**

    > [!NOTE]
    > **Why this matters:** The preview chunk step produces internal document IDs, not case IDs. The linking step, called enrichment, checks the case mapping and adds court/date fields for filtered searches. **public.case_opinion_chunks** stores chunks and embeddings; **public.cases** stores the full source opinions.

## Task 5: Load the citation graph

You will load the dataset's citations into an Apache AGE graph. Your agent will follow these links to find related court cases.

1. Run **Task 5 Cell 1**, which starts with **import time**, to load the citation graph.
1. Watch the **case_graph_load** status and the number of processed rows. Wait for the run to finish.
1. Check that the final message says **case_graph is ready** and reports counts of case nodes and unique **REF** links (edges). The cell checks these counts against the source data.
1. If the run fails, times out, or reports changed source facts, stop and read the error before rerunning. Do not reset the graph to bypass the check.

    > [!NOTE]
    > A **case** node represents a court case. A **REF** edge points from a case to another case it cites. This pipeline is started manually and only adds data; it does not replace existing graph data. It uses supplied citations, not model-generated relationships.

## Task 6: Build the keyword and vector indexes

You will create indexes to search full opinions by keyword and chunks by meaning. Both indexes must be ready before the agent uses them.

1. Run **Task 6 Cell 1**, which starts with **conn = psycopg.connect(**DB_CONFIG)**, to build the keyword index.
1. Check that the output says **BM25 index created on cases.opinion**. Review the ranked search results for **water leaking**.
1. Run **Task 6 Cell 2**, which starts with **DISKANN_INDEX_NAME = "idx_case_opinion_chunks_diskann"**.
1. Check that **idx_case_opinion_chunks_diskann** is valid and ready. Either build type is acceptable: quantized (compressed vectors) or full-precision.
1. Check that Tasks 4 and 5 finished without failed checks. Resolve any failures before continuing to Task 7.

    > [!NOTE]
    > BM25 finds keyword matches in full opinions. DiskANN finds chunks with similar meaning. Court and date fields on the chunk table let vector searches filter results while using the index.

## Task 7: Explore the schema and citation graph

You will use the PostgreSQL extension to view the tables, embeddings, and citation links you created.

1. In the **PostgreSQL** extension, right-click the lab database and select **Visualize Schema**.
1. Use the eye icons to hide all schemas except **public**.

    ![Visualize Schema](media/visualize-schema.png)

1. Find the columns in both tables. **public.cases** stores full opinions. **public.case_opinion_chunks** stores chunks, embeddings, and court/date fields.
1. Find **cases.id** and **case_opinion_chunks.doc_id**. Task 4 linked each chunk's **doc_id** to its source case's **id**. This view shows column definitions, not their values or chunk counts. No relationship line is expected: the chunk table has no declared foreign key.
1. Under **Frontier Tour Lab HorizonDB**, right-click **postgres** and select **New Query**. Paste the SQL below, then select the query editor's play button to run it against **Frontier Tour Lab HorizonDB**. It finds one case with multiple chunks and displays up to ten of them.

    ```sql
    WITH sample_case AS (
        SELECT doc_id, COUNT(*) AS total_chunks
        FROM public.case_opinion_chunks
        GROUP BY doc_id
        HAVING COUNT(*) > 1
        ORDER BY doc_id
        LIMIT 1
    )
    SELECT
        c.id AS case_id,
        c.name AS case_name,
        ch.doc_id,
        ch.chunk_index,
        s.total_chunks,
        LEFT(ch.chunk_text, 120) AS chunk_preview
    FROM sample_case AS s
    JOIN public.cases AS c ON c.id = s.doc_id
    JOIN public.case_opinion_chunks AS ch ON ch.doc_id = c.id
    ORDER BY ch.chunk_index
    LIMIT 10;
    ```

1. Check that **case_id** and **doc_id** match in every row. The case ID repeats, but **chunk_index** changes: these are different chunks of the same case. **total_chunks** is the case's full chunk count; **chunk_preview** shows the first 120 characters of each displayed chunk.

    > [!NOTE]
    > If no rows appear, review Task 4's validation output for failed checks or chunks not linked to cases. If every check passed, no case has multiple chunks. This query only selects cases with more than one chunk.

1. In the VS Code **Explorer**, open **code** > **show_graph.sql** in a PostgreSQL query window.
1. Select the query editor's play button. If prompted for a connection, select **Frontier Tour Lab HorizonDB**.

    ![HorizonDB connection](media/horizondb-connection.png)

1. If prompted for the HorizonDB password, enter your lab VM password: `@lab.VirtualMachine(Win11-Pro-Base).Password`

1. Select a case node and follow a **REF** edge. The linked node represents a case cited by the first case. You are now ready for the next part of the lab.

    ![Graph Visualization](media/2.1-graph-visualization.png)

    > [!NOTE]
    > Tables, vector indexes, and the AGE graph share one HorizonDB database. Their matching case IDs let the application combine results without a separate vector or graph database.

## Next Steps

> Select **Next >** to proceed to the next part of the lab.
