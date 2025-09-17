# Cloud-Cost-Monitoring-Dashboard
related to Cloud Cost Monitoring Dashboard
cloud-cost-dashboard/
├── app.py                  # Flask app
├── cost_fetcher.py         # AWS cost fetch logic
├── requirements.txt
└── templates/
    └── dashboard.html      # HTML Template

requirements.txt
boto3
Flask
pandas
matplotlib

cost_fetcher.p
import boto3
import datetime
import pandas as pd

def get_cost_data():
    client = boto3.client('ce')  # Cost Explorer client

    today = datetime.date.today()
    start = today.replace(day=1).isoformat()
    end = today.isoformat()

    response = client.get_cost_and_usage(
        TimePeriod={'Start': start, 'End': end},
        Granularity='DAILY',
        Metrics=['UnblendedCost'],
        GroupBy=[
            {'Type': 'DIMENSION', 'Key': 'SERVICE'}
        ]
    )

    cost_data = []

    for result in response['ResultsByTime']:
        date = result['TimePeriod']['Start']
        for group in result['Groups']:
            service = group['Keys'][0]
            amount = float(group['Metrics']['UnblendedCost']['Amount'])
            cost_data.append({
                'Date': date,
                'Service': service,
                'Cost': round(amount, 2)
            })

    df = pd.DataFrame(cost_data)
    return df


app.py
from flask import Flask, render_template
from cost_fetcher import get_cost_data
import matplotlib.pyplot as plt
import os

app = Flask(__name__)

@app.route("/")
def dashboard():
    df = get_cost_data()

    # Aggregate cost by service
    service_costs = df.groupby('Service')['Cost'].sum().sort_values(ascending=False)

    # Save bar chart
    plt.figure(figsize=(10,6))
    service_costs.plot(kind='bar')
    plt.title('AWS Cost by Service (MTD)')
    plt.ylabel('USD')
    plt.tight_layout()
    chart_path = 'static/cost_chart.png'
    os.makedirs('static', exist_ok=True)
    plt.savefig(chart_path)
    plt.close()

    total_cost = service_costs.sum()
    return render_template("dashboard.html", total_cost=round(total_cost, 2), chart_path=chart_path)

if __name__ == "__main__":
    app.run(debug=True)


HTML template 
<!DOCTYPE html>
<html>
<head>
    <title>AWS Cost Dashboard</title>
</head>
<body>
    <h1>AWS Cost Dashboard</h1>
    <p><strong>Total MTD Cost:</strong> ${{ total_cost }}</p>
    <img src="/{{ chart_path }}" alt="Cost Chart">
</body>
</html>


Run the app 
python app.py
