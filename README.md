<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./light.svg">
  <img src="./dark.svg" width="100%" alt="Mohamed Amine Ghazli — Master's student in Data Science and Big Data, focused on Data Engineering, Machine Learning, MLOps and AI Engineering">
</picture>

## About me

I'm Mohamed Amine Ghazli, a second-year master's student in Data Science and Big Data based in Morocco. I build data pipelines, machine learning models and applications that use them.

Two questions guide my projects. How can a dashboard keep up with changes in stock? How should a classifier decide when to flag a message as spam? I like following the data from the first event or training example to the decision a user sees.

I'm looking for an internship or a final-year master's project (PFE) in data engineering, machine learning or AI engineering.

## Technical focus

| Area | What I'm working on |
| --- | --- |
| Data Engineering | Moving stock events from a database outbox through Kafka and transforming them into a dashboard view. |
| Machine Learning | Applying NLP to text classification and exploring how decision thresholds affect predictions. |
| AI Engineering | Studying how retrieval-augmented generation (RAG) can ground answers in source documents. |
| MLOps & DataOps | Learning to make training runs reproducible, validate inputs and automate model evaluation. |
| Distributed Systems | Connecting services through APIs and handling duplicate events in real-time processing. |

## Featured projects

| Project | Technical domain | Description | Stack |
| --- | --- | --- | --- |
| [Inventory Service](https://github.com/ghazlio00o/inventory-service) | Data engineering | Reserves stock in database transactions and publishes outbox events to Kafka. A consumer updates the dashboard's read model. | TypeScript, Prisma, PostgreSQL, Python, Kafka |
| [SMS Spam Detection](https://github.com/ghazlio00o/sms-spam-detection) | Machine learning & NLP | Trains a logistic regression classifier on TF-IDF features. A web interface displays the API's prediction and spam probability. | scikit-learn, Django REST Framework, Next.js |
| [API Gateway](https://github.com/ghazlio00o/api-gateway) | Distributed systems | Routes requests to services including inventory, checks their readiness and handles upstream timeouts. | Python, FastAPI, HTTPX |
| [Calculator CI](https://github.com/ghazlio00o/calculator-ci) | Continuous integration | Tests arithmetic endpoints with Supertest and configures Jenkins to run the test suite on checkout. | JavaScript, Express, Jest, Jenkins |

## Engineering toolbox

| Area | Tools used in my projects |
| --- | --- |
| Languages | Python, SQL, TypeScript, JavaScript |
| Data Engineering | Apache Kafka, pandas, transactional outbox |
| Machine Learning & AI | scikit-learn, NumPy, TF-IDF, logistic regression |
| Databases | PostgreSQL, Prisma |
| Backend & APIs | FastAPI, HTTPX, Django REST Framework, Express |
| Infrastructure & DevOps | Docker Compose, Jenkins, Jest, Supertest |

## Current learning

- **Advanced machine learning and deep learning** — comparing how models represent text and evaluating classification errors.
- **MLOps and scalable data pipelines** — tracking experiments, versioning models and managing the model lifecycle as data changes.
- **AI application architecture** — exploring hybrid retrieval and reranking for document question answering. My [Hybrid RAG design](https://github.com/ghazlio00o/enterprise-hybrid-rag-platform) describes a proposed architecture using Qdrant, reciprocal rank fusion and a cross-encoder.

## Education

**Master's degree in Data Science & Big Data** · Second year, in progress · Morocco
