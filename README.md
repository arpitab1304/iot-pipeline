# 🌐 IoT Telemetry Data Pipeline using AWS

## 📌 Overview

This project demonstrates a **real-time IoT data pipeline** built using AWS cloud services.
Sensor data is published via MQTT, processed using AWS Lambda, and stored in DynamoDB for further analysis.

---

## 🏗️ Architecture

```
Device (MQTT Publisher)
        ↓
AWS IoT Core
        ↓
IoT Rule (SQL-based filtering)
        ↓
AWS Lambda (Data Processing)
        ↓
Amazon DynamoDB (Storage)
        ↓
(Optional) Amazon S3 (Backup/Storage)
```

---

## ⚙️ Technologies Used

* AWS IoT Core
* AWS Lambda (Python)
* Amazon DynamoDB
* Amazon S3 (optional)
* MQTT Protocol
* CloudWatch (Logging & Monitoring)

---

## 🚀 How It Works

1. A device publishes telemetry data using MQTT.
2. AWS IoT Core receives the message.
3. IoT Rule filters messages using SQL.
4. The rule triggers a Lambda function.
5. Lambda processes the data and stores it in DynamoDB.
6. (Optional) Data can also be stored in S3.

---

## 📡 MQTT Configuration

### Topic

```
devices/thermostat_01/telemetry
```

### Sample Payload

```json
{
  "value": 30.2
}
```

---

## 🧠 Lambda Function Logic

* Extracts value and topic from incoming event
* Converts data to appropriate format
* Stores data in DynamoDB with:

  * device_id (Partition Key)
  * timestamp (Sort Key)

---

## 📊 DynamoDB Table Structure

| Attribute   | Type   | Key Type      |
| ----------- | ------ | ------------- |
| device_id   | String | Partition Key |
| timestamp   | String | Sort Key      |
| temperature | Number | Attribute     |

---

## 📁 Project Structure

```
iot-telemetry-project/
│
├── lambda/
│   └── lambda_function.py
│
├── screenshots/
│   ├── dynamodb.png
│   ├── lambda.png
│   ├── iot-rule.png
│
├── architecture.png
├── README.md
└── report.pdf
```

---

## 🧪 Testing

* Use AWS IoT MQTT Test Client
* Publish messages to the topic
* Verify:

  * Lambda logs in CloudWatch
  * Data in DynamoDB

---

## 🐞 Challenges Faced

* IAM permission issues (Lambda invocation & S3 access)
* DynamoDB Decimal vs Float handling
* MQTT topic wildcard confusion
* Lambda event structure mismatch

---

## 🔮 Future Enhancements

* Add real-time dashboard (Node-RED / Grafana)
* Implement alerts for threshold values
* Store data in S3 for analytics
* Integrate Machine Learning for predictions

---

## 👨‍💻 Author

**Arpita**

---

## ⭐ Acknowledgement

This project was developed as part of learning and implementing **AWS IoT and Serverless Architecture**.
