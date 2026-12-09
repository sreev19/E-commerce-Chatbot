# 🛒 E-Commerce AI Chatbot Using RAG and Text-to-SQL

## 📌 Project Overview

The E-Commerce AI Chatbot is a Generative AI-powered conversational application designed to assist customers with product discovery, shopping-related queries, and frequently asked questions.

The application combines Retrieval-Augmented Generation (RAG), semantic routing, natural language-to-SQL conversion, and Large Language Models (LLMs) to provide relevant responses based on customer intent.

Unlike traditional chatbots that rely on predefined responses, this system dynamically identifies the purpose of a user's question and routes it to the appropriate processing pipeline.

The application supports two primary query types:

- **FAQ Queries:** Customer support, return policies, payment methods, refunds, and general information.
- **Product Queries:** Product recommendations, price comparisons, discounts, ratings, and brand-specific searches.

The system uses Llama 3.3 through the Groq API, ChromaDB for semantic retrieval, SQLite for structured product information, and Streamlit for the conversational interface.

## 🎯 Problem Statement

E-commerce platforms contain large product catalogs and extensive customer support information.

Customers often face difficulties when:

- Searching for products within a specific budget.
- Comparing product prices and discounts.
- Finding products based on ratings and brands.
- Understanding return and refund policies.
- Navigating multiple product pages.
- Finding answers to common shopping-related questions.

Traditional keyword-based search systems may struggle to understand complex natural language requests.

This project addresses these challenges by implementing an intelligent conversational assistant capable of understanding user intent, retrieving relevant information, and generating natural language responses.

## 🎯 Project Objectives

- Develop an intelligent e-commerce conversational assistant.
- Automatically classify customer queries using semantic routing.
- Implement RAG-based FAQ question answering.
- Convert natural language questions into SQL queries.
- Retrieve structured product information from SQLite.
- Generate context-aware responses using an LLM.
- Implement semantic search using vector embeddings.
- Build an interactive chatbot interface.
- Demonstrate multiple AI processing pipelines within a single application.

## 🚀 Key Features

- Interactive conversational chatbot.
- Automatic user intent classification.
- Two independent query-processing pipelines.
- RAG-based FAQ retrieval.
- Natural language-to-SQL generation.
- Semantic similarity-based search.
- ChromaDB vector database integration.
- SQLite product database containing 903 records.
- Product filtering by brand, price, discount, and rating.
- Product recommendations with purchase links.
- Llama 3.3 integration through Groq.
- Prompt engineering for context-grounded responses.
- Chat history using Streamlit session state.
- Web scraping and product data extraction notebook.
- CSV-to-SQLite data conversion.
- Basic SQL execution restrictions.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Conversational web interface |
| Llama 3.3 | Large language model |
| Groq | LLM inference API |
| Semantic Router | User intent classification |
| Hugging Face | Embedding model integration |
| Sentence Transformers | Semantic text embeddings |
| ChromaDB | Vector database and FAQ retrieval |
| SQLite | Structured product database |
| Pandas | Data manipulation and processing |
| Selenium | Browser automation and web scraping |
| BeautifulSoup | HTML parsing dependency |
| Python-dotenv | Environment variable management |
| Regular Expressions | SQL extraction and data cleaning |
| Jupyter Notebook | Product data extraction workflow |

## 📂 Project Structure

```text
E-Commerce-AI-Chatbot/
│
├── app/
│   ├── main.py
│   ├── router.py
│   ├── faq.py
│   ├── sql.py
│   ├── db.sqlite
│   │
│   └── resources/
│       ├── faq_data.csv
│       ├── ecommerce_data_final.csv
│       ├── architecture-diagram.png
│       └── product-ss.png
│
├── web-scrapping/
│   ├── flipkart_data_extraction.ipynb
│   ├── csv_to_sqlite.py
│   ├── flipkart_product_data.csv
│   ├── flipkart_product_links.csv
│   ├── duplicate_products.csv
│   └── unavailable_products.csv
│
├── requirements.txt
└── README.md
```

### File Description

| File | Description |
|---|---|
| main.py | Streamlit chatbot interface and query orchestration |
| router.py | Semantic intent classification |
| faq.py | FAQ ingestion, semantic retrieval, and answer generation |
| sql.py | SQL generation, execution, and response generation |
| db.sqlite | SQLite product database |
| faq_data.csv | Frequently asked questions and answers |
| ecommerce_data_final.csv | Complete product dataset |
| flipkart_data_extraction.ipynb | Product scraping and data preprocessing |
| csv_to_sqlite.py | CSV-to-SQLite database conversion |
| requirements.txt | Application dependencies |

## 📊 Dataset Description

The application uses two different types of knowledge sources.

### 1. Product Dataset

**File:** `app/resources/ecommerce_data_final.csv`

**Total records:** 903

The dataset contains footwear-related product information collected from Flipkart.

| Column | Description |
|---|---|
| product_link | URL of the product |
| title | Product name |
| brand | Product brand |
| price | Product price in Indian rupees |
| discount | Discount represented as a decimal |
| avg_rating | Average customer rating |
| total_ratings | Total number of customer ratings |

For example, a discount value of `0.5` represents a 50% discount.

The product information is stored in a local SQLite database for structured querying.

### 2. FAQ Dataset

**File:** `app/resources/faq_data.csv`

**Total records:** 10 question-answer pairs

The dataset contains frequently asked questions related to e-commerce customer support.

| Column | Description |
|---|---|
| question | Frequently asked customer question |
| answer | Corresponding predefined answer |

The FAQ knowledge base covers topics such as return policies, payment methods, discounts, order tracking, and refunds.

These are demonstration policies from the supplied dataset, not verified current Flipkart policies.

## 🏗️ System Architecture

![E-Commerce Chatbot Architecture](app/resources/architecture-diagram.png)

The application follows a multi-pipeline architecture.

```text
                    USER QUESTION
                          │
                          ▼
                 STREAMLIT CHATBOT
                          │
                          ▼
                  SEMANTIC ROUTER
                          │
              ┌───────────┴───────────┐
              │                       │
              ▼                       ▼
          FAQ ROUTE                SQL ROUTE
              │                       │
              ▼                       ▼
      Generate Embedding       LLM SQL Generation
              │                       │
              ▼                       ▼
       ChromaDB Search          SQL Extraction
              │                       │
              ▼                       ▼
      Retrieve Top 2 FAQs       SQLite Database
              │                       │
              ▼                       ▼
       Retrieved Context        Product Records
              │                       │
              ▼                       ▼
        LLM Generation         LLM Comprehension
              │                       │
              └───────────┬───────────┘
                          │
                          ▼
                 NATURAL LANGUAGE
                      RESPONSE
                          │
                          ▼
                  CHATBOT INTERFACE
```

## 🧠 Semantic Routing

Semantic routing is used to determine which processing pipeline should handle a customer's question.

Instead of relying on exact keyword matching, the system uses text embeddings to identify semantic similarity between user queries and predefined example utterances.

The routing mechanism is implemented in `router.py`.

### Embedding Model

```text
sentence-transformers/all-MiniLM-L6-v2
```

This embedding model converts text into 384-dimensional vector representations.

Semantically similar sentences tend to have similar vector representations.

### Supported Routes

#### FAQ Route

Handles questions related to customer support and platform information.

Example utterances:

- What is the return policy of the products?
- Do I get a discount with the HDFC credit card?
- How can I track my order?
- What payment methods are accepted?
- How long does it take to process a refund?

#### SQL Route

Handles questions related to structured product information.

Example utterances:

- I want to buy Nike shoes that have a 50% discount.
- Are there any shoes under Rs. 3000?
- Do you have formal shoes in size 9?
- Are there any Puma shoes on sale?
- What is the price of Puma running shoes?

The size-related utterance is a routing example. The current product database does not contain a dedicated shoe-size field.

### Route Initialization

```python
router = RouteLayer(
    routes=[faq, sql],
    encoder=encoder
)
```

The selected route determines which function processes the user query.

```python
def ask(query):
    route = router(query).name

    if route == "faq":
        return faq_chain(query)

    elif route == "sql":
        return sql_chain(query)

    else:
        return f"Route {route} not implemented yet"
```

This modular architecture allows additional processing routes to be introduced in the future.

## 🔍 Pipeline 1: RAG-Based FAQ Question Answering

The FAQ pipeline uses Retrieval-Augmented Generation to answer customer support questions using a predefined knowledge base.

### Step 1: FAQ Data Ingestion

The FAQ CSV file is loaded using Pandas.

Questions are extracted as documents, while their corresponding answers are stored as metadata.

```python
df = pandas.read_csv(path)

docs = df["question"].to_list()

metadata = [
    {"answer": ans}
    for ans in df["answer"].to_list()
]
```

Each document is assigned a unique identifier.

### Step 2: Embedding Generation

The application uses the Sentence Transformer embedding model:

```text
sentence-transformers/all-MiniLM-L6-v2
```

The embedding function converts FAQ questions into numerical vector representations.

### Step 3: ChromaDB Vector Storage

The generated embeddings and associated metadata are stored in a ChromaDB collection named:

```text
faqs
```

The collection stores:

- FAQ question documents.
- Vector embeddings.
- Corresponding answer metadata.
- Unique document identifiers.

The application uses an in-memory ChromaDB client.

FAQ data is ingested when the collection does not already exist in the current application process.

### Step 4: Semantic Retrieval

When a customer submits a question, ChromaDB performs a similarity search.

```python
result = collection.query(
    query_texts=[query],
    n_results=2
)
```

The system retrieves the two most relevant FAQ entries.

### Step 5: Context Construction

The answers associated with the retrieved questions are extracted from the metadata.

These answers are combined into a context string and supplied to the language model.

### Step 6: Context-Grounded Prompt Engineering

The LLM receives a prompt containing the retrieved context and customer question.

The prompt instructs the model to:

- Answer using only the supplied context.
- Avoid inventing information.
- Respond with "I don't know" when the answer is unavailable.

This approach is intended to reduce hallucinations, although it does not guarantee factual accuracy.

### Step 7: Answer Generation

The Groq API processes the prompt using the configured language model.

The generated response is returned to the Streamlit chatbot interface.

### FAQ Pipeline Summary

```text
Customer Question
        ↓
Semantic Embedding
        ↓
ChromaDB Similarity Search
        ↓
Top 2 Relevant FAQ Entries
        ↓
Extract Answer Metadata
        ↓
Context + Customer Question
        ↓
Llama 3.3 via Groq
        ↓
Generated Answer
```

## 🗄️ Pipeline 2: Natural Language-to-SQL

The SQL pipeline enables customers to retrieve structured product information without writing SQL queries manually.

### Step 1: Database Schema Context

The language model receives information about the product database schema.

**Database:** `db.sqlite`

**Table:** `product`

| Column | Data Type |
|---|---|
| product_link | TEXT |
| title | TEXT |
| brand | TEXT |
| price | INTEGER |
| discount | REAL |
| avg_rating | REAL |
| total_ratings | INTEGER |

The supplied database also contains an additional `index` column.

### Step 2: SQL Generation Using LLM

The user's natural language question is passed to the Groq-hosted language model.

The system prompt instructs the model to:

- Generate a single SQL query.
- Follow the supplied database schema.
- Use SQLite-compatible syntax.
- Use `LIKE` for brand matching.
- Avoid PostgreSQL-specific `ILIKE` syntax.
- Include all product fields using `SELECT *`.
- Return the generated query inside SQL tags.

### Example Natural Language Query

```text
Show me Nike shoes below Rs. 3000.
```

### Illustrative Generated SQL

```sql
SELECT *
FROM product
WHERE brand LIKE '%Nike%'
AND price < 3000;
```

The actual generated SQL may vary depending on the language model response.

### Step 3: SQL Extraction

The model is instructed to return SQL in the following format:

```xml
<SQL>
SELECT * FROM product;
</SQL>
```

Regular expressions extract the SQL statement from the generated response.

```python
pattern = "<SQL>(.*?)</SQL>"

matches = re.findall(
    pattern,
    sql_query,
    re.DOTALL
)
```

If no valid SQL-tagged response is found, the application returns an error message.

### Step 4: Basic SQL Validation

The application checks whether the generated query begins with `SELECT`.

```python
if query.strip().upper().startswith("SELECT"):
    with sqlite3.connect(db_path) as conn:
        df = pd.read_sql_query(query, conn)
        return df
```

This provides a basic restriction against directly executing modification statements.

However, prefix checking alone is not a complete SQL security mechanism.

### Step 5: Database Query Execution

The generated SQL query is executed against the local SQLite database.

Pandas retrieves the query results as a DataFrame.

### Step 6: Data Transformation

The retrieved product records are converted into a list of dictionaries.

```python
context = response.to_dict(
    orient="records"
)
```

This structured data is passed to the language model.

### Step 7: Data Comprehension

A second LLM call converts the retrieved product records into a natural language response.

The comprehension prompt instructs the model to include:

- Product title.
- Price in Indian rupees.
- Available discount.
- Average rating.
- Product purchase link.

Products are presented in a numbered list for readability.

### SQL Pipeline Summary

```text
Customer Question
        ↓
Database Schema + SQL Prompt
        ↓
LLM Generates SQL
        ↓
Extract SQL Using Regex
        ↓
Basic SELECT Validation
        ↓
Execute Against SQLite
        ↓
Retrieve Product Records
        ↓
LLM Data Comprehension
        ↓
Natural Language Product Recommendations
```

## 🤖 Large Language Model Configuration

The application uses the Groq API for language model inference.

The model is configured through environment variables.

The original project recommends:

```text
llama-3.3-70b-versatile
```

### SQL Generation Configuration

| Parameter | Value |
|---|---|
| LLM Provider | Groq |
| Recommended Model | Llama 3.3 70B Versatile |
| Temperature | 0.2 |
| Maximum Output Tokens | 1024 |

A relatively low temperature is used for SQL generation to encourage more consistent and structured responses.

The product data comprehension function also uses a temperature of 0.2.

The FAQ generation function uses the API's default generation settings.

## 🌐 Web Scraping and Data Collection

The project includes a Jupyter Notebook for extracting product information from Flipkart.

**Notebook:**

```text
web-scrapping/flipkart_data_extraction.ipynb
```

### Data Collection Workflow

1. Initialize the Selenium Chrome WebDriver.
2. Open the Flipkart website.
3. Search for footwear products.
4. Identify search result pagination links.
5. Collect product detail page URLs.
6. Remove duplicate product links.
7. Visit individual product pages.
8. Extract product information.
9. Clean extracted values.
10. Identify duplicate and unavailable products.
11. Export the collected data into CSV files.

### Extracted Information

- Product title
- Brand
- Product URL
- Price
- Discount
- Average rating
- Total number of ratings

### Data Cleaning

The notebook performs several preprocessing operations:

- Removes duplicate product URLs.
- Removes parenthesized information from product titles.
- Extracts numerical values from price strings.
- Converts discount percentages into decimal values.
- Removes comma separators from rating counts.
- Identifies duplicate products using selected product attributes.
- Tracks unavailable products and failed extraction attempts.

The notebook is configured to collect pagination links for 25 search result pages. However, its product detail extraction section is limited to the first 10 product links for demonstration purposes.

The supplied application dataset contains 903 records and is provided separately from this limited scraping demonstration.

## 📦 CSV-to-SQLite Conversion

The project includes a Python script for converting collected product information into a relational database.

**File:**

```text
web-scrapping/csv_to_sqlite.py
```

The script performs the following operations:

1. Establishes a SQLite database connection.
2. Creates the product table if it does not exist.
3. Loads product information from a CSV file.
4. Inserts product records using Pandas.
5. Closes the database connection.

### Table Creation

```sql
CREATE TABLE IF NOT EXISTS product (
    product_link TEXT,
    title TEXT,
    brand TEXT,
    price INTEGER,
    discount FLOAT,
    avg_rating FLOAT,
    total_ratings INTEGER
);
```

The existing application database is already populated, so running the conversion script is not required for normal chatbot usage.

## 🖥️ Application Interface

![E-Commerce Chatbot Interface](app/resources/product-ss.png)

The frontend is developed using Streamlit.

### Interface Features

- Conversational chat input.
- User and assistant message containers.
- Automatic intent classification.
- Natural language responses.
- Product recommendation lists.
- Product links.
- Session-based chat history.

### Chat History Management

The application uses Streamlit session state to store conversation messages.

```python
if "messages" not in st.session_state:
    st.session_state["messages"] = []
```

Each user query and assistant response is appended to the message history.

The conversation is displayed when Streamlit reruns the application.

The stored history is used for displaying previous messages. It is not passed to the LLM as conversational context.

## ⚙️ Installation and Setup

### Prerequisites

Ensure that the following are available:

- Python 3.10 or 3.11 recommended
- Git
- pip
- Internet connection
- Groq account and API key
- Google Chrome, only if running the optional scraping notebook

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/E-Commerce-AI-Chatbot.git
```

Replace `YOUR_USERNAME` with your GitHub username.

Navigate to the project directory:

```bash
cd E-Commerce-AI-Chatbot
```

### Step 2: Create a Virtual Environment

```bash
python -m venv venv
```

Activate the virtual environment.

**Windows — Command Prompt:**

```bash
venv\Scripts\activate
```

**Windows — PowerShell:**

```powershell
.\venv\Scripts\Activate.ps1
```

**Linux or macOS:**

```bash
source venv/bin/activate
```

### Step 3: Install Dependencies

Upgrade pip:

```bash
python -m pip install --upgrade pip
```

Install the required packages:

```bash
pip install -r requirements.txt
```

The supplied requirements file contains:

```text
streamlit
pandas
pandasql
python-dotenv
groq
semantic-router[local]
chromadb
sentence_transformers
```

The requirements file is located in the repository root, not inside the `app` directory.

The original implementation uses older Semantic Router and ChromaDB APIs. If compatibility errors occur, install compatible versions or migrate the relevant code to newer APIs.

### Step 4: Create a Groq API Key

1. Visit https://console.groq.com/
2. Create an account or sign in.
3. Navigate to the API Keys section.
4. Generate a new API key.
5. Copy the API key.

API availability and usage limits depend on the Groq account and selected model.

### Step 5: Configure Environment Variables

Create a file named `.env` inside the `app` directory.

```text
app/
├── .env
├── main.py
├── router.py
├── faq.py
└── sql.py
```

Add the following environment variables:

```env
GROQ_API_KEY=your_groq_api_key_here
GROQ_MODEL=llama-3.3-70b-versatile
```

Replace the API key placeholder with your actual Groq API key.

If the specified model is no longer available, select a compatible model from the Groq Console and update the `GROQ_MODEL` variable.

Never upload your actual API key or `.env` file to GitHub.

### Step 6: Verify Required Data Files

Ensure that the following files are available:

```text
app/db.sqlite
app/resources/faq_data.csv
app/resources/ecommerce_data_final.csv
```

The SQLite database contains the product records required by the SQL pipeline.

The FAQ CSV file is required by the RAG pipeline.

No separate database server or manual database configuration is required.

### Step 7: Configure .gitignore

Create a `.gitignore` file in the repository root.

```text
.env
venv/
.venv/
__pycache__/
*.pyc
.idea/
.vscode/
.ipynb_checkpoints/
.pytest_cache/
```

Do not exclude `app/db.sqlite` if you intend to distribute the supplied product database and have permission to do so.

### Step 8: Run the Application

Execute the following command from the repository root:

```bash
streamlit run app/main.py
```

Alternatively:

```bash
python -m streamlit run app/main.py
```

### Step 9: Access the Chatbot

The application should automatically open in your default browser.

If it does not, navigate to:

```text
http://localhost:8501
```

The embedding model may be downloaded automatically during the first execution.

The FAQ vector collection is initialized when the application starts.

To stop the application, press `Ctrl + C` in the terminal.

## 🚀 How to Use the Application

1. Launch the Streamlit application.
2. Enter a shopping-related question in the chat input.
3. The semantic router identifies the query type.
4. FAQ questions are processed through the RAG pipeline.
5. Product questions are processed through the SQL pipeline.
6. The language model generates a response.
7. The chatbot displays the answer.
8. Continue asking additional questions.

## 💬 Example Queries

### Customer Support Queries

```text
What is your return policy?

What payment methods are accepted?

How can I track my order?

Do you offer credit card discounts?

How long does it take to process a refund?

What is your policy on defective products?
```

### Product Search Queries

```text
Show me Nike shoes below Rs. 3000.

Find Puma shoes with a discount above 40%.

Show me the top 5 highest-rated shoes.

Find running shoes for women.

Show products with ratings above 4.5.

Find shoes priced between Rs. 1000 and Rs. 2000.

Show me products with more than 500 customer ratings.

Recommend affordable sports shoes.
```

The responses depend on the records available in the supplied database.

## 🔄 Optional: Run the Web Scraping Notebook

The chatbot can run without executing the scraping notebook.

To explore the product data collection process, install the additional dependencies:

```bash
pip install selenium beautifulsoup4 lxml jupyter
```

Navigate to the scraping directory:

```bash
cd web-scrapping
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
flipkart_data_extraction.ipynb
```

Run the notebook cells sequentially.

The notebook requires Google Chrome and a compatible Selenium WebDriver environment.

Website structure changes, access restrictions, and network conditions may affect the scraping process.

Ensure that any data collection complies with the website's terms and applicable permissions.

### Generate a SQLite Database

After preparing the product CSV file, execute:

```bash
python csv_to_sqlite.py
```

The script generates a `db.sqlite` file in the current working directory using `flipkart_product_data.csv`.

To use the newly generated database in the chatbot, place it inside the `app` directory.

Back up the original database before replacing it.

The conversion script appends records to an existing table, so repeated execution may introduce duplicate records.

## 🔧 Troubleshooting

### Invalid Groq API Key

Verify that the `.env` file contains a valid API key.

Restart the application after updating environment variables.

### Model Not Found

Check whether the configured model is available in the Groq Console.

Update the `GROQ_MODEL` environment variable if necessary.

### Semantic Router Import Error

The project uses the legacy `RouteLayer` API.

Newer Semantic Router releases may require changes to the routing implementation or installation of a compatible older version.

### ChromaDB Collection Error

The project expects collection objects returned by `list_collections()` to have a `name` attribute.

Some ChromaDB versions return collection names directly.

Use a compatible version or update the collection existence check.

### Embedding Model Download Failure

Ensure that your internet connection allows Hugging Face model downloads.

### Database Not Found

Verify that the following file exists:

```text
app/db.sqlite
```

### FAQ Data Not Found

Verify that the following file exists:

```text
app/resources/faq_data.csv
```

### SQL Execution Error

The LLM may generate invalid SQL or reference unsupported database fields.

Try rephrasing the question using available attributes such as brand, price, discount, and rating.

### Port Already in Use

Launch the application using another port:

```bash
streamlit run app/main.py --server.port 8502
```

## 💡 Technical Concepts Demonstrated

- Generative AI
- Large Language Models
- Retrieval-Augmented Generation
- Natural Language Processing
- Semantic Routing
- Intent Classification
- Text Embeddings
- Vector Databases
- Semantic Similarity Search
- Natural Language-to-SQL
- Prompt Engineering
- LLM API Integration
- Context-Grounded Generation
- Structured Data Retrieval
- SQL Query Generation
- Relational Database Management
- Regular Expressions
- Web Scraping
- Browser Automation
- Data Cleaning
- Conversational UI Development
- Environment Variable Management
- Modular Python Programming

## 🏭 Potential Business Applications

| Application | Potential Use |
|---|---|
| E-commerce | Conversational product discovery |
| Customer Support | Automated FAQ assistance |
| Retail | Product filtering and recommendations |
| Product Catalogs | Natural language database search |
| Inventory Management | Conversational inventory queries after integration |
| Business Analytics | Natural language access to structured business data |
| Online Marketplaces | AI-assisted shopping experiences |

These represent potential applications of the architecture rather than separately implemented production features.

## 📈 Project Outcome

The project demonstrates how structured and unstructured information retrieval can be combined within a single Generative AI application.

By integrating semantic routing, RAG, natural language-to-SQL conversion, vector databases, and relational databases, the chatbot processes different categories of customer queries through specialized pipelines.

The system provides a conversational interface for accessing product information and customer support knowledge without requiring users to navigate complex search interfaces or write database queries manually.

## ⚠️ Current Limitations

- The chatbot currently supports only FAQ and SQL routes.
- The product database contains a static snapshot of footwear-related product information.
- Product prices, discounts, and availability are not synchronized with Flipkart in real time.
- The FAQ knowledge base contains only 10 question-answer pairs.
- ChromaDB storage is in-memory rather than persistent.
- Chat history is displayed but not used as LLM conversational context.
- Product recommendations are query-based rather than personalized.
- The database does not contain dedicated size or inventory availability fields.
- Generated SQL is restricted using basic prefix validation rather than comprehensive SQL security controls.
- Large query results may exceed the language model's context limits.
- Generated responses may contain inaccurate information.
- Routing accuracy and RAG performance have not been formally evaluated.
- The application does not include user authentication.
- Dependency versions are not pinned.
- The application is a proof of concept rather than a production-ready e-commerce assistant.

## 🔮 Future Enhancements

- Add conversational memory.
- Support follow-up questions with contextual understanding.
- Implement personalized product recommendations.
- Integrate live product inventory APIs.
- Add product image previews.
- Introduce shopping cart functionality.
- Support order tracking through external APIs.
- Expand the FAQ knowledge base.
- Implement persistent vector storage.
- Introduce hybrid semantic and keyword retrieval.
- Add document reranking.
- Evaluate RAG performance using RAGAS.
- Evaluate semantic routing accuracy.
- Implement SQL parsing and validation using SQLGlot.
- Use read-only database connections.
- Introduce SQL query limits and execution timeouts.
- Add prompt injection protection.
- Implement structured LLM outputs.
- Introduce caching and response streaming.
- Add authentication and user-specific chat history.
- Develop REST APIs using FastAPI.
- Add automated testing.
- Implement Docker containerization.
- Deploy the application to a cloud platform.

## Disclaimer

This project is intended for educational and Generative AI demonstration purposes only.

Product prices, ratings, discounts, and links are based on the supplied dataset and may not reflect current marketplace information.

Generated responses should be independently verified before making purchase decisions.

---

**Project Domain:** Generative AI and E-Commerce

**Project Type:** Multi-Pipeline AI Chatbot

**AI Techniques:** RAG, Semantic Routing, Text-to-SQL

**LLM:** Llama 3.3

**LLM Provider:** Groq

**Embedding Model:** all-MiniLM-L6-v2

**Vector Database:** ChromaDB

**Relational Database:** SQLite

**Application Framework:** Streamlit

**Programming Language:** Python
