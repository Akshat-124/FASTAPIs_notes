# FastAPI Notes — Introduction & Why APIs Matter for ML Engineers

## 1. What is an API?
API stands for **Application Programming Interface**.

An API acts as a bridge/connector between:
* Frontend (Website, Mobile App)
* Backend (Server, Database, ML Model)

### Simple Restaurant Analogy
* **Customer** → Frontend
* **Kitchen** → Backend
* **Waiter** → API

The waiter:
1. Takes request from customer
2. Sends it to kitchen
3. Brings response back

Similarly, API:
1. Receives request from frontend
2. Sends it to backend/model
3. Returns response

---

## 2. Why APIs are Important in Machine Learning
Building an ML model alone is not enough.

A trained model inside Jupyter Notebook cannot be directly used by:
* Websites
* Mobile apps
* Other applications

So we need a way to expose the model to the outside world. That is where APIs come in.

### ML Workflow
**Without API**
User ❌ cannot directly access:
* `.pkl`
* `.pt`
* `.h5`
* ML code

**With API**
Flow becomes:
`User → Frontend → API → ML Model → Prediction → API → Frontend`

API:
* Receives input data
* Passes data to model
* Gets prediction
* Returns result in JSON format

---

## 3. Traditional Monolithic Architecture
Earlier applications used:
**Monolithic Architecture**
Frontend + Backend + Business Logic all tightly connected in one system.

### Problems
1. **Difficult Scaling**: If traffic increases, the entire application must scale. Not efficient.
2. **Hard to Support Multiple Platforms**: Need separate logic for Website, Android, iOS.
3. **Difficult Third-Party Integration**: Example - MakeMyTrip, Goibibo could not easily access hotel/flight systems.
4. **Tight Coupling**: Changing one component may affect whole application.

---

## 4. Modern API-Based Architecture
Modern systems separate frontend and backend.

### Architecture
Frontend Apps (Web / Android / iOS)
↓
API
↓
Backend Services / Database / ML Models

---

## 5. Benefits of API-Based Architecture
1. **Decoupling**: Frontend and backend work independently.
2. **Reusability**: One backend can serve Website, Android app, iOS app.
3. **Scalability**: Backend can scale independently.
4. **Easier Third-Party Access**: External companies can consume APIs securely. (Example: Payment APIs, Maps APIs, Weather APIs).
5. **Better ML Deployment**: Instead of sharing model files, deploy model behind API. Users interact through endpoints.

---

## 6. API in AI/ML Systems
In ML projects:
`Input Data → API → ML Model → Prediction → JSON Response`

### Example
**Request**
```json
{
  "age": 24,
  "salary": 50000
}
```

**Response**
```json
{
  "prediction": "Approved"
}
```

---

## 7. Why Learn FastAPI?
FastAPI is:
* Modern Python web framework
* Used to build APIs quickly
* High performance
* Easy syntax
* Best for ML deployment

---

## 8. Advantages of FastAPI
1. **Very Fast**: Built on Starlette and Pydantic. Performance close to NodeJS & Go.
2. **Easy to Learn**: Clean and beginner-friendly syntax.
3. **Automatic Documentation**: FastAPI automatically creates Swagger UI and API docs.
4. **Type Validation**: Uses Python type hints. Example: `def predict(age: int):`
5. **Great for ML Engineers**: Easy integration with Scikit-learn, TensorFlow, PyTorch, XGBoost.

---

## 9. Real-World ML Deployment Flow
1. Train Model
2. Save Model
3. Create FastAPI Backend
4. Expose API Endpoint
5. Deploy on Cloud
6. Frontend / Users Consume API

---

## 10. Series Roadmap
**Part 1: FastAPI Fundamentals**
* Routing
* GET/POST
* Request handling
* Response handling

**Part 2: Connecting ML Models**
* Load trained model
* Prediction APIs
* JSON responses

**Part 3: Deployment**
* Docker
* AWS
* Cloud hosting

---

## 11. Important Interview Point
**Difference Between Backend and API**
* **Backend**: Complete server-side logic.
* **API**: Medium/interface through which frontend communicates with backend.

---

## 12. Core Takeaway
In AI/ML, the real value comes not just from training models but from making them accessible to real users through APIs.

FastAPI helps ML engineers:
* Serve models
* Build scalable systems
* Deploy production-ready AI applications
