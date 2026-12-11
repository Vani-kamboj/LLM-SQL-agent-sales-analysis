
# LLM SQL Agent for Retail Sales Analysis

## Objective
To build a simple tool where anyone can ask questions about sales data in plain English, without writing SQL. An LLM reads the question, writes the SQL query, runs it on the database, and returns the answer.

## Why I built it
Data analysts often spend time writing the same kinds of queries again and again. I wanted to test whether an LLM could handle this step, and how reliable it is when answering business questions about sales.

## What I tried
1. Loaded a retail sales dataset (1,000 transactions) with pandas.
2. Stored the data in a SQLite database.
3. Connected the database to an LLM using LangChain and Groq (Qwen model).
4. Built a SQL agent that explores the table, writes a query, runs it, and explains the result.
5. Asked it business questions, such as:
   - Which product category has the highest total sales?
   - Who spends more on average, male or female customers?
   - Which age group buys the most?
   - Which category sells best among customers under 30?
   - What is the highest-value transaction in each category?
   - How are total sales spread across the months?

## Tools used
Python, pandas, SQLite, LangChain, Groq (Qwen model)

## What I wanted to learn
- How an LLM turns a plain-English question into a SQL query
- How well it understands vague questions (for example, "sells best" can mean quantity or revenue)
- Where the LLM needs a human check, such as math and charts

## How to run
1. `pip install langchain-groq langchain-community langchain-experimental pandas`
2. Get a free API key at console.groq.com
3. Run the notebook from top to bottom and paste your key when asked (it is never saved in the notebook)
