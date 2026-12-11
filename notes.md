# Temperature

- Low temperature means less randomness. 

- High temperature means more random outputs.

- If your model is doing a work which requires creativity, go with high temperature. 

- If your model is doing work which doesnt require creativity like data extraction(summarizing a big chunk of data: You always want the important stuff, not random stuff) going with a lower temperature is a better idea.

- Low Temperature (0.0 - 0.3)

Factual responses
Coding assistance
Data extraction
Content moderation

Medium Temperature (0.4 - 0.7)

Summarization
Educational content
Problem-solving
Creative writing with constraints

High Temperature (0.8 - 1.0)

Brainstorming
Creative writing
Marketing content
Joke generation

# AI evaluation systems

- Core pipeline evulation

- Get a dataset from claude.

- Test and grade datasets.

# Clear Communication

Being "clear" means:


Use simple language that anyone can understand
State exactly what you want without beating around the bush
Lead with a straightforward statement of Claude's task

Instead of writing something vague like "I need to know about those things people put on their roofs that use sun - those solar panel things, I think they're called," be direct and write: "Write three paragraphs about how solar panels work."

# Direct Instructions

Being "direct" focuses on how you structure your request:


Use instructions, not questions
Start with direct action verbs like "Write," "Create," or "Generate"

Rather than asking "I was reading about renewable energy and geothermal energy sounds neat. What countries use it?" try: "Identify three countries that use geothermal energy. Include generation stats for each."

# Prompting

1. Be clear and direct

2. Be spesific

3. Add guideliness and steps

4. Use XML tags to delineate the contents.

# Tool Use

Tools allow Claude to access information from the outside world, extending its capabilities beyond what it learned during training.

By default, Claude only knows information from its training data and can't access current events, real-time data, or external systems.

Tool use solves this limitation by creating a structured way for Claude to request and receive fresh information.

# What Are Tool Functions?

A tool function is a plain Python function that gets executed automatically when Claude decides it needs extra information to help a user.

# Best Practices for Tool Functions

When writing tool functions, follow these guidelines:


Use descriptive names: Both your function name and parameter names should clearly indicate their purpose

Validate inputs: Check that required parameters aren't empty or invalid, and raise errors when they are

Provide meaningful error messages: Claude can see error messages and might retry the function call with corrected parameters

The validation is particularly important because Claude learns from errors. If you raise a clear error like "Location cannot be empty", Claude might try calling the function again with a proper location value.

# Generating Tool Schemas

Instead of writing JSON schemas from scratch, you can use Claude itself to generate them. Here's the process:


1. Copy your tool function code
2. Go to Claude and ask it to write a JSON schema for tool calling
3. Include the Anthropic documentation on tool use as context
4. Let Claude generate a properly formatted schema following best practices

The prompt should be something like: "Write a valid JSON schema spec for the purposes of tool calling for this function. Follow the best practices listed in the attached documentation."

# The Multi-Turn Tool Pattern

Here's what happens behind the scenes when Claude needs multiple tools:


1. User asks: "What day is 103 days from today?"

2. Claude responds with a tool use block requesting get_current_datetime

3. Your server calls the function and returns the result

4. Claude realizes it needs more information and requests add_duration_to_datetime

5. Your server calls that function and returns the result

6. Claude now has enough information to provide the final answer

# RAG

Retrieval Augmented Generation (RAG) is a technique that helps you work with large documents that are too big to fit into a single prompt. Instead of cramming everything into one massive prompt, RAG breaks documents into chunks and only includes the most relevant pieces when answering questions.

# Benefits of RAG

Claude can focus on only the most relevant content
Scales up to very large documents
Works with multiple documents
Smaller prompts cost less and run faster

# Challenges with RAG

Requires a preprocessing step to chunk documents

Need a search mechanism to find "relevant" chunks

Included chunks might not contain all the context Claude needs

Many ways to chunk text - which approach is best?

For example, you could split documents into equal-sized portions, or you could create chunks based on document structure like headers and sections. Each approach has trade-offs you'll need to evaluate for your specific use case.

# Chunking Types

1. Size-Based Chunking

This method is easy to implement and works with any type of document, but it has clear downsides:


Words get cut off mid-sentence

Chunks lose important context from surrounding text

Section headers might be separated from their content

2. Structure-Based Chunking

This approach gives you the cleanest, most meaningful chunks because each one represents a complete section. However, it only works when you have guarantees about your document structure. 

Many real-world documents are plain text or PDFs without clear structural markers.

3. Semantic-Based Chunking

Semantic-based chunking is the most sophisticated approach. You divide text into sentences, then use natural language processing to determine how related consecutive sentences are. You build chunks from groups of related sentences.


This method is computationally expensive but produces the most relevant chunks. It requires understanding the meaning of individual sentences and is more complex to implement than the other strategies.

# Embeddings

Each number in an embedding is essentially a "score" for some quality of the input text. However, here's the important caveat: we don't know precisely what each number represents.

While it's helpful to imagine that one number might represent "how happy the text is" or "how much the text talks about oceans," these are just conceptual examples. The actual meaning of each dimension is learned by the model during training and isn't directly interpretable by humans.

# BM25

BM25 (Best Match 25) is a popular algorithm for lexical search in RAG systems. Here's how it processes a search query:

Step 1: Tokenize the query Break the user's question into individual terms. For example, "a INC-2023-Q4-011" becomes ["a", "INC-2023-Q4-011"].


Step 2: Count term frequency See how often each term appears across all your documents. Common words like "a" might appear 5 times, while specific terms like "INC-2023-Q4-011" might appear only once.


Step 3: Weight terms by importance Terms that appear less frequently get higher importance scores. The word "a" gets low importance because it's common, while "INC-2023-Q4-011" gets high importance because it's rare.


Step 4: Find best matches Return documents that contain more instances of the higher-weighted terms.

# How Cache Breakpoints Work

When you place a cache breakpoint in a message, Claude caches all the processing work up to and including that breakpoint. Content after the breakpoint is processed normally without caching.

For the cache to be useful in follow-up requests, the content must be identical up to the breakpoint. Even small changes like adding the word "please" will invalidate the cache and force Claude to reprocess everything.

# MCP

Model Context Protocol (MCP) is a communication layer that provides Claude with context and tools without requiring you to write a bunch of tedious integration code. Think of it as a way to shift the burden of tool definitions and execution away from your server to specialized MCP servers.

# MCP Client

The MCP client serves as the communication bridge between your server and MCP servers. Think of it as your access point to all the tools that an MCP server provides. When you need to use external tools or services, the client handles all the message passing and protocol details for you.

# Message Types

Message Types

Once connected, the client and server exchange specific message types defined in the MCP specification. The main message types you'll work with are:

ListToolsRequest/ListToolsResult: The client asks the server "what tools do you provide?" and gets back a list of available tools.

CallToolRequest/CallToolResult: The client asks the server to run a specific tool with certain arguments, then receives the results.

# Defining tools for MCP

Building an MCP server becomes much simpler when you use the official Python SDK. Instead of manually writing complex JSON schemas for tools, the SDK handles all that complexity for you with decorators and type hints.

# MCP Resources

Resources in MCP servers allow you to expose data to clients, similar to GET request handlers in a typical HTTP server. They're perfect for scenarios where you need to fetch information rather than perform actions.

# MCP Prompts

Prompts in MCP servers let you define pre-built, high-quality instructions that clients can use instead of writing their own prompts from scratch. Think of them as carefully crafted templates that give better results than what users might come up with on their own.


Why Use Prompts?

Let's say you want Claude to reformat a document into markdown. A user could just type "convert report.pdf to markdown" and it would work fine. But they'd probably get much better results with a thoroughly tested prompt that includes specific instructions about formatting, structure, and output requirements.

# Workflows

Workflows are a predefined series of calls to Claude designed to solve a known problem or set of problems. You use workflows when you can picture the flow of steps ahead of time - essentially when you know the exact sequence needed to complete a task.


Think of workflows as breaking down a big task into much smaller, more specific subtasks. Each step focuses on a single area, which allows Claude to work more precisely.

# Agents

With agents, Claude gets a set of basic tools and is expected to formulate a plan to use these tools to complete a task. Unlike workflows, you don't know exactly what tasks will be provided, so the system needs to be more adaptive.


Agents can creatively figure out how to handle a wide variety of challenges by combining tools in unexpected ways.


# Benefits of Workflows

Claude can focus on one subtask at a time, generally leading to higher accuracy

Far easier to evaluate and test, since you know each exact step

More predictable and reliable execution

Better suited for solving specific, well-defined problems

# Benefits of Agents

Allow for more flexible user experience

Far more flexible task completion - Claude can combine tools in unexpected ways to complete a wide variety of tasks

Can handle novel situations that weren't anticipated during development

Can ask users for additional input when needed

# Downsides of Workflows

Far less flexible - dedicated to solving specific types of tasks

Generally more constrained user experience - you need to know the exact inputs to the flow

Require more upfront planning and design work

# Downsides of Agents

Lower successful task completion rate compared to workflows

More challenging to instrument, test, and evaluate since you often don't know what series of steps an agent will execute

Less predictable behavior
