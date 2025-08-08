# deploy-microservices

## 🛒 Product Price Comparison Application – Microservices Deployment Project

### 🔍 Overview
This project delivers a cloud-native, microservices-based product price comparison platform for CheckNBuy, a retail intelligence company. The solution integrates three independently deployable services—two backend APIs and one frontend interface—using IBM Cloud Code Engine’s serverless infrastructure.

### 🧩 Architecture
The application comprises:
- **Product Details Microservice (Python)**: Provides product metadata and dropdown population.
- **Dealer Pricing Microservice (Node.js)**: Supplies dealer-specific pricing data for selected products.
- **Dealer Evaluation Frontend (HTML/JS)**: Enables users to search products, view dealer offers, and compare prices.

Each microservice is containerised and deployed independently, ensuring scalability, modularity, and ease of maintenance.

### 🚀 Deployment Workflow
1. **Environment Setup**
   - IBM Cloud CLI with Code Engine plugin
   - Git for repository cloning
   - Optional: Docker for local builds

2. **Microservice Deployment**
   - Deploy Python-based Product Details API to Code Engine
   - Deploy Node.js-based Dealer Pricing API to Code Engine
   - Clone and configure Dealer Evaluation frontend with API endpoints
   - Deploy frontend to Code Engine

3. **Integration Validation**
   - Confirm product dropdown is populated
   - Verify dealer listings per product
   - Display individual and aggregated dealer pricing

### ✅ Outcomes
Upon completion, the application will:
- Demonstrate seamless integration of microservices via RESTful APIs
- Provide a responsive UI for real-time product and pricing comparison
- Showcase serverless deployment best practices using IBM Cloud Code Engine

### 📸 Deliverables
- Deployment screenshots for each microservice
- Updated frontend code with live API endpoints
- Functional UI demonstrating product selection, dealer listing, and price comparison

---

Would you like this adapted into a CV bullet point, GitHub README, or portfolio summary next?
