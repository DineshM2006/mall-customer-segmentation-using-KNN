# Mall Customer Segmentation Deployment

## Quick Start

1. Navigate to the project directory:
   ```
   cd C:\Users\lucif\Desktop\mall_customer_deploy
   ```

2. Create and activate virtual environment:
   ```
   python -m venv venv
   venv\\Scripts\\activate
   ```

3. Install dependencies:
   ```
   pip install -r requirements.txt
   ```

4. Run the app:
   ```
   streamlit run app.py
   ```

Open http://localhost:8501 in your browser.

for External browser here the link to check :https://mall-customer-segmentation-using-knn-gbqhfvhurbqpvv5hfpqrdf.streamlit.app/


## Features
- Predict customer segment based on Annual Income and Spending Score.
- Interactive visualization with your position marked.
- Cached model for speed.

## Deployment to Cloud
- Push to GitHub.
- Deploy on [Streamlit Cloud](https://share.streamlit.io/).

Model: KMeans(5 clusters) fitted on Mall Customers dataset.

