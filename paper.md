## LLM As DBA

## Xuanhe Zhou

### Tsinghua University

### Beijing, China

### zhouxuan19@mails.tsinghua.edu.cn

## Guoliang Li

### Tsinghua University

### Beijing, China

### liguoliang@tsinghua.edu.cn

## Zhiyuan Liu

### Tsinghua University

### Beijing, China

### liuzy@tsinghua.edu.cn

## ABSTRACT

```
Database administrators (DBAs) play a crucial role in managing,
maintaining and optimizing a database system to ensure data avail-
ability, performance, and reliability. However, it is hard and tedious
for DBAs to manage a large number of database instances (e.g., mil-
lions of instances on the cloud databases). Recently large language
models (LLMs) have shown great potential to understand valuable
documents and accordingly generate reasonable answers. Thus, we
proposeD-Bot, aLLM-based database administrator that can con-
tinuously acquire database maintenance experience from textual
sources, and provide reasonable, well-founded, in-time diagnosis
and optimization advice for target databases. This paper presents a
revolutionaryLLM-centric framework for database maintenance,
including(𝑖)database maintenance knowledge detection from doc-
uments and tools,(𝑖𝑖)tree of thought reasoning for root cause
analysis, and(𝑖𝑖𝑖)collaborative diagnosis among multipleLLMs.
Our preliminary experimental results thatD-Botcan efficiently
and effectively diagnose the root causes and our code is available
at github.com/TsinghuaDatabaseGroup/DB-GPT.
```
## 1 INTRODUCTION

```
Limitations of DBAs.Currently, most companies still rely on
DBAs for database maintenance (DM, e.g., tuning, configuring,
diagnosing, optimizing) to ensure high performance, availability
and reliability of the databases. However, there isa significant gap
between DBAs and DM tasks. First, it takes a long time to train a DBA.
There are numerous relevant documents (e.g., administrator guides),
which can span over 10,000 pages for just one database product
and consumes DBAs several years to partially grasp the skills by
applying in real practice. Second, it is hard to obtain enough DBAs
to manage a large number of database instances, e.g. millions of
instance on cloud databases. Third, a DBA may not provide in-time
response in emergent cases (especially for correlated issues across
multiple database modules) and cause great financial losses.
Limitations of Database Tools.Many database products are
equipped with semi-automatic maintenance tools to relieve the
pressure of human DBAs [ 5 , 6 , 10 – 12 ]. However, they have sev-
eral limitations. First, they are built by empirical rules [ 4 , 24 ] or
small-scale ML models (e.g., classifiers [ 13 ]), which have poor text
processing capability and cannot utilize available documents to
answer basic questions. Second, they cannot flexibly generalize
to scenario changes. For empirical methods, it is tedious to man-
ually update rules by newest versions of documents. And learned
methods require costly model retraining and are not suitable for
online maintenance. Third, they cannot reason the root cause of an
anomaly like DBAs, such as looking up more system views based
```
```
xxxx
```
```
Query
Rewriter
```
```
Query
Planner
```
```
Query
Executor
```
## D-Bot

```
Rewrite logical query ...
```
```
Add lacking indexes ...
```
## Documents

```
Optimize query plan ...
```
```
System Configuration
```
```
Thought: High memory usage seems to be caused by
poor join performance and much inactive memory
Reasoning: Poor joins can be solved by plan optimization
Action: optimize_query_plan
```
```
Figure 1:LLMAs DBA
```
```
on the initial analysis results. This capability is vital to detect useful
information in complex cases.
Our Vision: A Human-Beyond Database Adminstrator.To this
end, we aim to builda human-beyond “DBA” that can tirelessly learn
from documents(see Figure 1), which, given a set of documents,
automatically (1) learns experience from documents, (2) obtains
status metrics by interacting with the database, (3) reasons about
possible root causes with the abnormal metrics, and (4) accordingly
gives optimization advice by calling proper tools.
Challenges.Recent advances in Large Language Models (LLMs)
have demonstrated superiority in understanding natural language,
generating basic codes, and using external tools. However, leverag-
ingLLMto design a “human-beyond DBA” is still challenging.
(1) Experience learning from documents.Just like human learners
taking notes in classes, althoughLLMshave undergone training on
vast corpus, important knowledge points (e.g., diagnosis experience)
cannot be easily utilized without careful attention. However, most
texts are of long documents (with varying input lengths and section
correlations) and different formats of the extracted experience can
greatly affect the utilization capability of theLLM.
(2) Reasoning by interacting with database.With the extracted
experience, we need to inspireLLMto reason about the given
anomalies. Different from basic prompt design in machine learning,
database diagnosis is an interactive procedure with the database
(e.g., looking up system views or metrics). However,LLMresponses
are often untrustworthy (“hallucination” problem), and it is critical
to design strategies that guideLLMto utilize proper interfaces of
the database and derive reasonable analysis.
(3) Mechanism for communication across multipleLLMs.Similar
to human beings, oneLLMalone may be stuck in sub-optimal
```
# arXiv:2308.05481v2 [cs.DB] 11 Aug 2023


solutions, and it is vital to derive a framework where multiple
LLMscollaborate to tackle complex database problems. By pooling
their collective intelligence, theseLLMscan provide comprehensive
and smart solutions that a singleLLMor even skilled human DBA
would struggle to think out.
Idea ofLLMas DBA.Based on above observations, we introduce
D-Bot, an LLM based database administrator. First,D-Bottrans-
forms documents into experiential knowledge by dividing them into
manageable chunks and summarizing them for further extraction
of maintenance insights withLLM. Second, it iteratively generates
and assesses different formats of task descriptions to assistLLMin
understanding the maintenance tasks better. Third,D-Botutilizes
external tools by employing matching algorithms to select appro-
priate tools and providingLLMwith instructions on how to use the
APIs of selected tools. Once equipped with the experience, tools,
and input prompt,LLMcan detect anomalies, analyze root causes,
and provide suggestions, following atree of thoughtstrategy to re-
vert to previous steps if a failure occurs. Moreover,D-Botpromotes
collaborative diagnosis by allowing multipleLLMsto communicate
based on predefined environmental settings, inspiring more robust
solutions via debate-like communications.
Contributions.We make the following contributions.
(1) We design aLLM-centric database maintenance framework, and
explore potential to overcome limitations of traditional strategies.
(2) We propose an effective data collection mechanism by(𝑖)de-
tecting experiential knowledge from documents and(𝑖𝑖)leveraging
external tools with matching algorithms.
(3) We propose a root cause analysis method that utilizesLLMand
tree search algorithm for accurate diagnosis.
(4) We propose an innovative concept of collaborative diagnosis
amongLLMs, thereby offering more comprehensive and robust
solutions to complex database problems.
(5) Our preliminary experimental results thatD-Botcan efficiently
and effectively diagnose the root causes.

## 2 PRELIMINARIES

```
Database Anomalies.In databases, there are five common prob-
lems that can negatively affect the normal execution status.(1)
Running Slow.The database exhibits longer response time than
expectancy, leading to bad execution performance.(2) Full Disk
Capacity.The database’s disk space is exhausted, preventing it from
storing new data.(3) Execution Errors.The database experiences
errors, potentially due to improper error handling in the application
(e.g., leaking sensitive data or system details) or issues within data-
base (e.g., improper data types).(4) Hanging.The database becomes
unresponsive, which is usually caused by long-running queries,
deadlocks, or resource contention.(5) Crashing.The database un-
expectedly shuts down, causing data inaccessible.For a mature
database product, each anomaly type is explained in the documenta-
tion and suitable to be learned byLLMs.
Observation Tools for Anomaly Detection.“Observability of
the database” is vital to detect above anomalies, including logs, met-
rics, and traces.(1) Logsare records of database events. For example,
PostgresSQL supports slow query logs (with error messages that
can help debug and solve execution issues), but these logs may
```
```
record a large scale of data and are generally not enabled in on-
line stage.(2) Metricscapture the aggregated database and system
statistics. For example, views like pg_stat_statements record the
templates and statistics of slow queries; tools like Prometheus [ 20 ]
provide numerous monitoring metrics, making it possible to cap-
ture the real time system status.(3) Tracesprovide visibility into
how requests behave during executing in the database. Different
from logs that help to identify the database problem, traces help to
locate the specific abnormal workload or application.
Optimization Tools for Anomaly Solving.Users mainly con-
cern how to restore to the normal status after an anomaly occurs.
Here we showcase some optimization tools. (1) For slow queries,
since most open-source databases are weak in logical transfor-
mation, there are external engines (e.g., Calcite with∼120 query
rewrite rules) and tuning guides (e.g., Oracle with over 34 trans-
formation suggestions) that help to optimize slow queries. (2) For
knob tuning, many failures (e.g., max_connections in Postgres)
or bad performance (e.g., memory management knobs) are cor-
related with database knobs (e.g., for a slow workload, incresae
innodb_buffer_pool_size in MySQL by 5% if the memory usage
is lower than 60%). Similarly, there are index tuning rules that
generate potentially useful indexes (e.g., taking columns within
the same predicate as a composite index). Besides, we can utilize
more advanced methods, such as selecting among heuristic meth-
ods [ 3 , 21 , 22 ] and learned methods [ 7 – 9 , 15 , 23 , 25 , 26 ] for problems
likeindex lacking, which is not within the scope of this paper.
We aim to designD-Bot, an LLM-based DBA, for automatically
diagnosing the database anomalies and use LLM to directly (or call
appropriate tools to indirectly) provide the root causes.
```
## 3 THE VISON OFD-BOT

```
ExistingLLMsare criticized for problems like “Brain in a Vat” [ 14 ].
Thus, it is essential to establish close connections betweenLLMs
and the target database, allowing us to guideLLMsin effectively
maintaining the database’s health and functionality. Hence, we
proposeD-Bot, which is composed of two stages.
First, in preparation stage,D-Botgenerates experience (from
documents) and prompt template (from diagnosis samples), which
are vital to guide online maintenance.
```
- Documents→Experience.Given a large volume of diverse,
    long, unstructured database documents (e.g., database man-
    ual, white paper, blogs), we first split each document into
    chunks that can be processed by theLLM. To aggregate
    correlated chunks together (e.g., chunk𝑣𝑖that explains the
    meaning of “bloat-table” and chunk𝑣𝑗that utilizes “bloat-
    table” in root cause analysis), we generate a summary for
    each chunk based on both its content and its subsections.
    Finally, we utilizeLLMto extract maintenance experience
    from chunks with similar summaries (Section 4).
- Prompt Template Generation.To helpLLMbetter under-
    stand the DM tasks, we iteratively generate and score dif-
    ferent formats of task descriptions using DM samples (i.e.,
    given the anomaly and solutions, askLLMto describe the
    task), and adopt task description that both scores high perfor-
    mance and is sensible to human DBAs (in cases of learning
    bias) forLLMdiagnosis (Section 5).


```
Figure 2: Overview ofD-Bot
```
Second, in maintenance stage, given an anomaly,D-Botiter-
atively reasons the possible root causes by taking advantages of
external tools and multi-LLMcommunications.

- External Tool Learning.For a given anomaly,D-Botfirst
    matches relevant tools using algorithms like Dense Retrieval.
    Next,D-Botprovides the tool APIs together with their de-
    scriptions to theLLM(e.g., function calls in GPT-4). After
    that,LLMcan utilize these APIs to obtain metric values or op-
    timization solutions. For example, in PostgresSQL,LLMcan
    acquire the templates of slowest queries in thepg_activity
    view. If these queries consume much CPU resource (e.g., over
    80%), they could be root causes and optimized with rewriting
    tool (Section 6).
- LLMDiagnosis.AlthoughLLMcan understand the func-
    tions of tool APIs, it still may generate incorrect API requests,
    leading to diagnosis failures. To solve this problem, we em-
    ploy thetree of thoughtstrategy, whereLLMcan go back
    to previous steps if the current step fails. It significantly
    increases the likelihood ofLLMsarriving at reasonable di-
    agnosis results (Section 7).
- Collaborative Diagnosis.A singleLLMmay execute only
    the initial diagnosis steps and end up early, leaving the prob-
    lem inadequately resolved. To address this limitation, we
    propose the use of multipleLLMsworking collaboratively.
    EachLLMplays a specific role and communicates by the en-
    vironment settings (e.g., priorities, speaking orders). In this
    way, we can enableLLMsto engage in debates and inspire
    more robust solutions (Section 8).

## 4 EXPERIENCE DETECTION FROM

## DOCUMENTS

Document learning aims to extract experience segments from tex-
tual sources, where the extracted segments are potentially useful in
different DM cases. For instance, when analyzing the root causes
of performance degradation,LLMutilizes the“many_dead_tuples”
experience to decide whether dead tuples have negatively affected
the efficiency of index lookup and scans.

Desired Experience Format.To ensureLLMcan efficiently uti-
lize the experience, each experience fragment should include four
fields. As shown in the following example,“name”helpsLLMto
understand the overall function;“content”explains how the root

```
cause can affect the database performance (e.g., the performance
hazards of many dead tuples);“metrics”provide hints of matching
with this experience segment, i.e.,LLMwill utilize this experience
if the abnormal metrics exist in the “metrics” field;“steps”provide
the detailed procedure of checking whether the root cause exists by
interacting with database (e.g., obtaining the ratio of dead tuples
and live tuples from table statistics views).
1 "name": "many_dead_tuples",
2 "content": "If the accessed table has too many dead tuples,
it can cause bloat-table and degrade performance",
3 "metrics": ["live_tuples", "dead_tuples", "table_size", "
dead_rate"],
4 "steps": "For each accessed table, if the total number of
live tuples and dead tuples is within an acceptable
limit (1000), and table size is not too big (50MB), it
is not a root cause. Otherwise, if the dead rate also
exceeds the threshold (0.02), it is considered a root
cause. And we suggest to clean up dead tuples in time."
```
```
LLMfor Experience Detection.It aims to detect experience seg-
ments that follow above format. Since different paragraphs within a
long document may be correlated with each other (e.g., the concept
of “bloat-table” appearing in “many_dead_tuples” is introduced in
another section), we explain how to extract experience segments
without losing the technical details.
Step1: Segmentation.Instead of partitioning documents into fixed-
length segments, we divide them based on the structure of the sec-
tion structures and their content. Initially, the document is divided
into chunks using the section separators. If a chunk exceeds the
maximum chunk size (e.g., 1k tokens), we further divide it recur-
sively into smaller chunks.
Step2: Chunk Summary.Next, for each chunk denoted as𝑥, a
summary𝑥.𝑠𝑢𝑚𝑚𝑎𝑟𝑦is created by feeding the content of𝑥into
LLMwith a summarization prompt𝑝𝑠𝑢𝑚𝑚𝑎𝑟𝑖𝑧𝑒:
```
```
𝑝𝑠𝑢𝑚𝑚𝑎𝑟𝑖𝑧𝑒=Summarize the provided chunk briefly···Your
summary will serve as an index for others to find technical
details related to database maintenance···Pay attention to
examples even if the chunks covers other topics.
```
```
The generated𝑥.𝑠𝑢𝑚𝑚𝑎𝑟𝑦acts as a textual index of𝑥, enabling
the matching of chunks containing similar content.
```

```
Step3: Experience Extraction.Once the summaries of the chunks
are generated,LLMparses the content of each chunk and compares
it with the summaries of other chunks having similar content, which
is guided by the extraction prompt𝑝𝑒𝑥𝑡𝑟𝑎𝑐𝑡. This way, experience
segments that correlate with the key points from the summaries
are detected.
```
```
𝑝𝑒𝑥𝑡𝑟𝑎𝑐𝑡=Given a chunk summary, extract diagnosis experi-
ence from the chunk. If uncertain, explore diagnosis experience
in chunks with similar summaries.
```
```
In our implementation, given a document, we useLLMto extract
experience segments into the above 4-field format.
Detected Maintenance Experience.In Figure 3, we showcase
the simplified diagnosis procedure together with some necessary
details, coming from chunks originally in different sections of the
given documents (e.g., the maintenance guide with over 100 pages).
```
1. Background Understanding.It’s crucial to grasp the con-
text of system performance, such as recent changes in customer
expectation, workload type, or even system settings.
2. Database Pressure Checking.This step identifies data-
base bottlenecks, such as tracking CPU usage and active ses-
sions; and monitoring system views (e.g.,pg_stat_activityand
pgxc_stat_activity) to focus on non-idle sessions.
3. Application Pressure Checking.If there is no apparent
pressure on the database or the resource consumption is very low
(e.g., CPU usage below 10% and only a few active sessions), it is
suggested to investigate the application side, such as exhausted ap-
plication server resources, high network latency, or slow processing
of queries by application servers.
4. System Pressure Checking.The focus shifts to examining
the system resources where the database is located, including CPU
usage, IO status, and memory consumption.
5. Database Usage Checking.Lastly, we can investigate sub-
optimal database usage behaviors, such as (1) addressing concur-
rency issues caused by locking waits, (2) examining database con-
figurations, (3) identifying abnormal wait events (e.g., io_event), (4)
tackling long/short-term performance declines, and (5) optimizing
poorly performing queries that may be causing bottlenecks.

## 5 DIAGNOSIS PROMPT GENERATION

Instead of directly mapping extracted experience to new cases,
next we explore how to teachLLMsto (1) understand the database
maintenance tasks and (2) reason over the root causes by itself.
Input Enrichment.With a database anomaly𝑥as input, we can
enrich𝑥with additional description information so called input
prompt𝑥′. On one hand,𝑥′helpsLLMto better understand the task
intent. On the other hand, since database diagnosis is generally a
complex task that involves multiple steps,𝑥′preliminarily implies
how to divide the complex task into sub-tasks in a proper order,
such that further enhancing the reasoning ofLLM.
From our observation, the quality of𝑥′can greatly impact the
performance ofLLMon maintenance tasks [ 27 ] (Figure 2). Thus,
we first utilizeLLMto suggest candidate prompts based on a small
set of input-output pairs (e.g., 5 pairs for a prompt). Second, we rank
these generated prompts based on a customized scoring function

```
(e.g., the ratio of detected root causes), and reserve the best prompts
(e.g., top-10) as candidates. Finally, we select the best one to serve
as the input prompt template for the incoming maintenance tasks.
```
## 6 EXTERNAL TOOL LEARNING

```
As we know, the efficient use of tools is a hallmark of human
cognitive capabilities [ 17 , 18 ]. When human beings encounter a
new tool, they start to understand the tool and explore how it works,
i.e., taking it as something with particular functions and trying to
understand what the functions are used for. Likewise, we aim to
inspire similar ability withinLLM.
Tool Retrieval.We first retrieve the appropriate tools for the
diagnosis task at hand, represented as𝐷𝑡. There are several methods
used, such as BM25,LLMEmbeddings, and Dense Retrieval.
(1) BM25, simply represented as𝑓(𝐷𝑡,𝑄)=BM25, is a common
probabilistic retrieval method that ranks tool descriptions (𝐷) based
on their relevance to the given anomaly (𝑄) [19].
(2)LLMEmbeddings, denoted as𝑓(𝐷𝑡,𝐿)=𝐿𝐿𝑀𝐸, are a method
that converts tool descriptions (𝐷𝑡) into embeddings (𝐸𝑡) usingLLM,
i.e.,𝐸𝑡=𝐿(𝐷𝑡). These embeddings capture the semantic meanings
in a multi-dimensional space, hence helping in finding related tools
even in the absence of keyword overlap,𝐷𝑡=𝐿𝐿𝑀𝐸(𝐸𝑡).
(3) Dense Retrieval, denoted as𝑓(𝑄,𝐷𝑡,𝑁)=𝐷𝑅, uses neural net-
works (𝑁) to generate dense representations of both the anomaly
(𝑄) and the tool descriptions (𝐷𝑡), separately denoted asDense𝑄
andDense𝐷. To retrieve the relevant tools, we calculate the simi-
larity betweenDense𝑄andDense𝐷, and rank them based on these
similarity scores.
The proper method for tool retrieval depends on the specific
scenarios.BM25is efficient for quick results with large volumes of
API descriptions in the tools and clear anomaly characters.LLM
Embeddingsexcel at capturing semantic and syntactic relationships,
which is especially useful when relevance isn’t obvious from key-
words (e.g., different metrics with similar functions).Dense Retrieval
is ideal for vague anomaly, which captures context and semantic
meaning, but is more computational costly.
```
## 7 LLMDIAGNOSIS

```
Tree Search Algorithm usingLLM.To avoid diagnosis failures
caused by the incorrect actions (e.g., non-existent API name) derived
byLLM, we propose to utilize thetree of thoughtstrategy that can
guideLLMto go back to previous actions if the current action fails.
Step1: Tree Structure Initialization.We initialize a tree structure,
where root node is the diagnosis request (Figure 4). Utility methods
are utilized to manipulate the tree structure, and UCT score for node
𝑣are computed based on the modifications during planning, i.e.,
UCT(𝑣)=𝑤𝑛((𝑣𝑣))+𝐶·
```
#### √︃

```
ln(𝑁)
𝑛(𝑣), where
```
```
ln(𝑁)
𝑛(𝑣) denotes the selection
frequency and𝑤(𝑣)denotes the success ratio of detecting root
causes. Note, the action of𝑛(𝑣fails to call tool API,𝑤(𝑣)equals -1.
Step2: Simulate Execution.This step kickoffs the execution of
simulations starting from the root node of the tree. It involves
selecting nodes based on specific standard (e.g., detected abnormal
metrics). If the criteria for selecting a new node is met, a new node is
chosen; otherwise, the node with the highest UCT value is selected.
```

```
Figure 3: The outline of diagnosis experience extracted from documents.
```
```
Figure 4: ExampleLLMdiagnosis by tree of thought
```
Step3: Existing Node Reflection.For each node in the path from the
root node to the selected node, reflections are generated based on
decisions made at previous nodes. For example, we count onLLM
to rethink the benefits of analyzing non-resource relevant metrics.
IfLLMdecides the action cannot find any useful information, the
UCT value will be reduced and set to that of its parent node. In this
way, we can enhance the diagnosis efficiency.
Step4: Terminal Condition.IfLLMcannot find any more root
cause (corresponding to a leaf node) for a threshold time (e.g., five),
the algorithm ends andLLMoutputs the final analysis based on the
detected root causes.

## 8 COLLABORATIVE DIAGNOSIS FOR

## COMPLEX CASES

A singleLLMmay be limited in its ability to fully resolve a problem
(e.g., stuck in initial steps). Collaborative diagnosis involves the
utilization of multipleLLMsto collectively address complex cases
by leveraging their unique role capabilities. This section introduces
the communicative framework for database diagnosis [1, 16].

- Agents.In the communicative framework, agents can be
    undertaken by human beings orLLMs. Humans can pro-
    videLLMagents with scenario requirements (e.g., business
    changes over the incoming period) and prior knowledge (e.g.,
    historical anomalies). On the other hand, eachLLMagent

```
is dedicated to a distinct domain of functions. For example,
we include threeLLMagents in the initial implementation:
(1) Chief DBA is responsible for collaboratively diagnosing
and detecting root causes with other agents; (2) CPU Agent
is specialized in CPU usage analysis and diagnosis, and (3)
Memory Agent focuses on memory usage analysis and diag-
nosis. EachLLMagent can automatically invoke tool APIs to
retrieve database statistics, extract external knowledge, and
conduction optimizations. For instance, CPU Agent utilizes
the monitoring toolPrometheusto check CPU usage metrics
within specific time periods, and determine the root causes
of high CPU usage by matching with extracted experience
(Section 4). Note, if CPU/memory agents cannot report useful
analysis, Chief DBA is responsible to detect other potential
problems, such as those on the application side.
```
- Environment Settings.We need to set a series of principles
    for the agents to efficiently communicate, such as(1) Chat
    Order:To avoid the mutual negative influence, we only al-
    low oneLLMagent to “speak” (i.e., appending the analysis
    results to the chat records to let other agents know) at a
    time. To ensure flexible chat (e.g., if an agent cannot detect
    anything useful, it should not speak), we rely on Chief DBA
    to decide which agent to speak in each iteration (diagnosis
    scheduling);(2) Visibility:By default, we assume the analysis
    results of agents can be seen by each other, i.e., within the
    same chat records. In the future, we can split agents into
    different groups, where each group is in charge of different
    database clusters/instances and they do not share the chat
    records;(3) Selectoris vital to filter invalid analysis that may
    mislead the diagnosis directions;(4) Updaterworks to update
    agent memory based on the historical records.
- Chat Summary .For a complex database problem, it re-
    quires agents dozens of iterations to give in-depth analy-
    sis, leading to extremely long chat records. Thus, it is vi-
    tal to effectively summarize the critical information from
    chat records without exceeding the maximal length ofLLM
    prompts. To the end, we progressively summarize the lines


```
Table 1: Diagnosis performance of single root causes ( : legal diagnosis results; : accurate diagnosis results).
```
```
Type Root Cause Description LLM+Metrics D-Bot
Data Insert INSERT_LARGE_DATA Long execution time for large data insertions
```
```
Slow
Query
```
```
FETCH_LARGE_DATA Fetching of large data volumes
REDUNDANT_INDEX Unnecessary and redundant indexes in tables
LACK_STATISTIC_INFO Outdated statistical info affecting execution plan
MISSING_INDEXES Missing indexes causing performance issues
POOR_JOIN_PERFORMANCE Poor performance of Join operators
CORRELATED_SUBQUERY Non-promotable subqueries in SQL
```
```
Concurrent
Transaction
```
```
LOCK_CONTENTION Lock contention issues
WORKLOAD_CONTENTION Workload concentration affecting SQL execution
CPU_CONTENTION Severe external CPU resource contention
IO_CONTENTION IO resource contention affecting SQL performance
```
```
of a record used with tools, including inputs for certain tools
and the results returned by these tools. Based on the current
summary, it extracts the goals intended to be solved with
each call to the tool, and forms a new summary, e.g.,
```
```
[Current summary]
```
- I know the start and end time of the anomaly.
    [New Record]
    Thought: Now that I have the start and end time of the
    anomaly, I need to diagnose the causes of the anomaly
    Action: is_abnormal_metric
    Action Input: {“start_time”: 1684600070, “end_time”:
    1684600074, “metric_name”: “cpu_usage”}
    Observation: “The metric is abnormal”
    [New summary]
- I know the start and end time of the anomaly.
- I searched for is_abnormal_metric, and I now know that the
    CPU usage is abnormal.

With this communicative framework and well-defined communi-
cation principles, the collaborative diagnosis process among human
andLLMagents becomes more efficient (e.g., parallel diagnosis) and
effective (e.g., chat records could trigger investigating of in-depth
metric observation and root cause analysis).

## 9 PRELIMINARY EXPERIMENT RESULTS

Demonstration.As illustrated in Figure 5,Chief DBAmonitors
the status of the database to detect anomalies. Upon recognizing a
new anomaly,Chief DBAnotifies both theMemory AgentandCPU
Agent. These agents independently assess the potential root causes
and communicate their findings (the root causes and recommended
solutions) to theChief DBA. Subsequently, theChief DBAconsol-
idates the diagnostic results for the user’s convenience. In initial
iterations, these agents generally gather limited information, and
so they will continue for multiple iterations until the conclusion
ofChief DBAis nearly certain or no further valuable information
can be obtained. Additionally, during the diagnosis, users have the
option to participate by offering instructions and feedback, such as
verifying the effectiveness of a proposed optimization solution.

```
Figure 5: A basic demonstration ofD-Bot.
```
```
Diagnosis Performance Comparison.We compare the perfor-
mance ofD-Botagainst a baseline, namelyllm+Metrics. Both of
the two methods are deployed with the OpenAI model GPT-4 [ 2 ]
alongside metrics and views from PostgreSQL and Prometheus.
The evaluation focuses on basic single-cause problems as detailed
in Table 1. Besides, we also offer a multi-cause diagnosis example
presented in theAppendix-B.
Preliminary results indicate thatLLM+MetricsandD-Botcan
achieve a highlegality rate(producing valid responses to specific
database issues). However, it is a “dangerous behavior” forLLM
+Metrics, which actually has very lowsuccess rate (infrequent pro-
vision of the correct causes). In contrast,D-Botachieves both high
legal rate and success rate. The reasons are three-fold.
First,LLM+Metricsconducts very basic reasoning and often
misses key causes. For example, for theINSERT_LARGE_DATA
case,LLM+Metricsonly finds “high number of running processes”
with thenode_procs_runningmetric, and stops early. In contrast,
```

```
D-Botnot only finds the high concurrency problem, but analyze
the operation statistics in the database process and identifies“high
memory usage due to heavy use of UPDATE and INSERT operations
on xxx tables”by looking up thepg_stat_statementsview.
Second,LLM+Metricsoften “makes up” reasons without
substantial knowledge evidence. For example, for theCORRE-
LATED_SUBQUERYcase,LLM+Metricsobserves SORT operations
in logged queries, and incorrectly attributes the cause to “frequent
reading and sorting of large amount of data”, thereby ending the
diagnostic process. Instead,D-Botcross-references with the query
optimization knowledge, and then finds the correlated-subquery
structure might be the performance bottleneck, with additional
extracted information like estimated operation costs.
Third,LLM+Metricsmeet trouble in deriving appropriate solu-
tions.LLM+Metricsoften gives very generic optimization solutions
(e.g., “resolve resource contention issues”), which are useless in
practice. Instead, leveraging itstool retrievalcomponent,D-Bot
can learn to give specific optimization advice (e.g., invoking query
transformation rules, adjusting the work_mem parameter) or gather
more insightful information (e.g., “calculate the total cost of the
plan and check whether the cost rate of the sort or hash operators
exceeds the cost rate threshold”).
This evaluation reveals the potential ofD-Botin going beyond
mere anomaly detection to root cause analysis and provision of
actionable suggestions. Despite these advancements, from the basic
deployment ofD-Bot, there are still some unresolved challenges.
First, it is tricky to share the maintenance experience (e.g., varying
metric and view names) across different database products. Second,
it is labor-intensive to adequately prepare extensive number of
anomaly-diagnosis data, which is essential to fine-tune and direct
less-capableLLMs(e.g., those smaller than 10B) to understand the
complex database knowledge and apply in maintenance.
```
## 10 CONCLUSION

In this paper, we propose a vision ofD-Bot, anLLM-based data-
base administrator that can continuously acquire database main-
tenance experience from textual sources, and provide reasonable,
well-founded, in-time diagnosis and optimization advice for target
databases.We will continue to complete and improve this work with
our collaborators.

## REFERENCES

```
[1] [n.d.]. https://github.com/OpenBMB/AgentVerse. Last accessed on 2023-8.
[2] [n.d.]. https://openai.com/. Last accessed on 2023-8.
[3]Surajit Chaudhuri and Vivek R. Narasayya. 1997. An Efficient Cost-Driven Index
Selection Tool for Microsoft SQL Server. InVLDB. 146–155.
[4]Karl Dias, Mark Ramacher, Uri Shaft, Venkateshwaran Venkataramani, and Gra-
ham Wood. 2005. Automatic Performance Diagnosis and Tuning in Oracle. In
Second Biennial Conference on Innovative Data Systems Research, CIDR 2005, Asilo-
mar, CA, USA, January 4-7, 2005, Online Proceedings. http://www.cidrdb.org, 84–94.
http://cidrdb.org/cidr2005/papers/P07.pdf
[5]Shiyue Huang, Ziwei Wang, Xinyi Zhang, Yaofeng Tu, Zhongliang Li, and Bin Cui.
```
2023. DBPA: A Benchmark for Transactional Database Performance Anomalies.
Proc. ACM Manag. Data1, 1 (2023), 72:1–72:26. https://doi.org/10.1145/
[6] Prajakta Kalmegh, Shivnath Babu, and Sudeepa Roy. 2019. iQCAR: inter-Query
Contention Analyzer for Data Analytics Frameworks. InProceedings of the 2019
International Conference on Management of Data, SIGMOD Conference 2019, Ams-
terdam, The Netherlands, June 30 - July 5, 2019, Peter A. Boncz, Stefan Manegold,
Anastasia Ailamaki, Amol Deshpande, and Tim Kraska (Eds.). ACM, 918–935.
https://doi.org/10.1145/3299869.
[7]Jan Kossmann, Alexander Kastius, and Rainer Schlosser. 2022. SWIRL: Selection
of Workload-aware Indexes using Reinforcement Learning. InEDBT. 2:155–2:168.

```
[8]Hai Lan, Zhifeng Bao, and Yuwei Peng. 2020. An Index Advisor Using Deep
Reinforcement Learning. InCIKM. 2105–2108.
[9]Gabriel Paludo Licks, Júlia Mara Colleoni Couto, Priscilla de Fátima Miehe, Re-
nata De Paris, Duncan Dubugras A. Ruiz, and Felipe Meneguzzi. 2020. SmartIX:
A database indexing agent based on reinforcement learning.Appl. Intell.50, 8
(2020), 2575–2588.
[10]Ping Liu, Shenglin Zhang, Yongqian Sun, Yuan Meng, Jiahai Yang, and Dan
Pei. 2020. FluxInfer: Automatic Diagnosis of Performance Anomaly for Online
Database System. In39th IEEE International Performance Computing and Commu-
nications Conference, IPCCC 2020, Austin, TX, USA, November 6-8, 2020. IEEE, 1–8.
https://doi.org/10.1109/IPCCC50635.2020.
[11]Xiaoze Liu, Zheng Yin, Chao Zhao, Congcong Ge, Lu Chen, Yunjun Gao, Dimeng
Li, Ziting Wang, Gaozhong Liang, Jian Tan, and Feifei Li. 2022. PinSQL: Pinpoint
Root Cause SQLs to Resolve Performance Issues in Cloud Databases. In38th IEEE
International Conference on Data Engineering, ICDE 2022, Kuala Lumpur, Malaysia,
May 9-12, 2022. IEEE, 2549–2561. https://doi.org/10.1109/ICDE53745.2022.
[12]Xianglin Lu, Zhe Xie, Zeyan Li, Mingjie Li, Xiaohui Nie, Nengwen Zhao, Qingyang
Yu, Shenglin Zhang, Kaixin Sui, Lin Zhu, and Dan Pei. 2022. Generic and Robust
Performance Diagnosis via Causal Inference for OLTP Database Systems. In22nd
IEEE International Symposium on Cluster, Cloud and Internet Computing, CCGrid
2022, Taormina, Italy, May 16-19, 2022. IEEE, 655–664. https://doi.org/10.1109/
CCGrid54584.2022.
[13]Minghua Ma, Zheng Yin, Shenglin Zhang, and et al. 2020. Diagnosing Root
Causes of Intermittent Slow Queries in Large-Scale Cloud Databases.Proc. VLDB
Endow.13, 8 (2020), 1176–1189. https://doi.org/10.14778/3389133.
[14]Yuxi Ma, Chi Zhang, and Song-Chun Zhu. 2023. Brain in a Vat: On Miss-
ing Pieces Towards Artificial General Intelligence in Large Language Mod-
els. CoRRabs/2307.03762 (2023). https://doi.org/10.48550/arXiv.2307.
arXiv:2307.
[15]R. Malinga Perera, Bastian Oetomo, Benjamin I. P. Rubinstein, and Renata
Borovica-Gajic. 2021. DBA bandits: Self-driving index tuning under ad-hoc,
analytical workloads with safety guarantees. InICDE. 600–611.
[16]Chen Qian, Xin Cong, Cheng Yang, Weize Chen, Yusheng Su, and et al. 2023. Com-
municative Agents for Software Development.arXiv preprint arXiv:2307.
(2023).
[17]Yujia Qin, Shengding Hu, Yankai Lin, and et al. 2023. Tool learning with founda-
tion models.arXiv preprint arXiv:2304.08354(2023).
[18]Yujia Qin, Shihao Liang, Yining Ye, Kunlun Zhu, Lan Yan, Yaxi Lu, Yankai Lin,
Xin Cong, Xiangru Tang, Bill Qian, Sihan Zhao, Runchu Tian, Ruobing Xie, Jie
Zhou, Mark Gerstein, Dahai Li, Zhiyuan Liu, and Maosong Sun. 2023. Tool-
LLM: Facilitating Large Language Models to Master 16000+ Real-world APIs.
arXiv:cs.AI/2307.
[19]Stephen Robertson, Hugo Zaragoza, et al.2009. The probabilistic relevance
framework: BM25 and beyond.Foundations and Trends®in Information Retrieval
3, 4 (2009), 333–389.
[20] James Turnbull. 2018.Monitoring with Prometheus. Turnbull Press.
[21]Gary Valentin, Michael Zuliani, Daniel C. Zilio, Guy M. Lohman, and Alan Skelley.
```
2000. DB2 Advisor: An Optimizer Smart Enough to Recommend Its Own Indexes.
InICDE. 101–110.
[22]Kyu-Young Whang. 1987. Index Selection in Relational Databases.Foundations
of Data Organization(1987), 487–500.
[23]Wentao Wu, Chi Wang, Tarique Siddiqui, Junxiong Wang, Vivek R. Narasayya,
Surajit Chaudhuri, and Philip A. Bernstein. 2022. Budget-aware Index Tuning
with Reinforcement Learning. InSIGMOD Conference. 1528–1541.
[24]Dong Young Yoon, Ning Niu, and Barzan Mozafari. 2016. DBSherlock: A Perfor-
mance Diagnostic Tool for Transactional Databases. InProceedings of the 2016
International Conference on Management of Data, SIGMOD Conference 2016, San
Francisco, CA, USA, June 26 - July 01, 2016, Fatma Özcan, Georgia Koutrika, and
Sam Madden (Eds.). ACM, 1599–1614. https://doi.org/10.1145/2882903.
[25]Xuanhe Zhou, Chengliang Chai, Guoliang Li, and Ji Sun. 2020. Database meets
artificial intelligence: A survey.IEEE Transactions on Knowledge and Data Engi-
neering34, 3 (2020), 1096–1116.
[26]Xuanhe Zhou, Luyang Liu, Wenbo Li, Lianyuan Jin, Shifu Li, Tianqing Wang,
and Jianhua Feng. 2022. AutoIndex: An Incremental Index Management System
for Dynamic Workloads. InICDE. 2196–2208.
[27]Yongchao Zhou, Andrei Ioan Muresanu, Ziwen Han, Keiran Paster, Silviu Pitis,
Harris Chan, and Jimmy Ba. 2022. Large Language Models Are Human-Level
Prompt Engineers. (2022). arXiv:2211.01910 [http://arxiv.org/abs/2211.](http://arxiv.org/abs/2211.)


## A APPENDIX - PROMPTS



## B APPENDIX - TEST CASES



