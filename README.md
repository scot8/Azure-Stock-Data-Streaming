# Real-Time Stock Data Processing with Azure Event Hubs and Stream Analytics

###Note: Codes, screenshots have been attached in seperate folders if require more investigation "codes", "screenshots"

## Overview
This project demonstrates the setup of a real-time data processing pipeline using **Azure Event Hubs**, **Azure Stream Analytics**, and **Azure Blob Storage**. The pipeline filters stock market data based on specific conditions and stores the results in Blob Storage for further use. The project consists of two tasks:
1. Filtering stock data with prices over $30.
2. Enhancing the pipeline to include additional fields and filter data with prices over $20.

---

## Task 1: Real-Time Stock Data Processing (Price > $30)

### Pipeline Steps

#### **1. Create Azure Event Hubs**
1. Log in to the **Azure Portal**.
2. Navigate to **Event Hubs** and create a namespace:
   - Namespace Name: `StockDataNamespace`
   - Pricing Tier: Standard
3. Within the namespace, create an **Event Hub**:
   - Event Hub Name: `StockData`.

#### **2. Send Sample Data Using Data Explorer**
1. Open the Event Hub you created.
2. Go to **Data Explorer** > **Send Events**.
3. Use the following sample dataset:
   ```json
   {
    "symbol": "ABCD",
    "price": {
        "currency": "USD",
        "value": 49.8
    },
    "volume": 69575,
    "market_Cap": {
        "currency": "USD",
        "value": 480792.7
    },
    "open": 46.73,
    "high": 57.04,
    "low": 41.42,
    "close": 55.09 }
   ```

#### **3. Create Azure Stream Analytics Job**
1. Go to **Stream Analytics** and create a new job:
   - Job Name: `streamJob`
   - Hosting Environment: Cloud
2. Add an **Input**:
   - Source Type: Event Hub
   - Event Hub Namespace: `xamEventHub`
   - Event Hub Name: `StockData`
3. Add an **Output**:
   - Sink Type: Blob Storage
   - Storage Account: Your Blob Storage account
   - Container Name: `container1`
   - Serialization Format: JSON

#### **4. Define the Query**
Use the following query to filter stocks with prices greater than $30:
```sql
SELECT
    symbol AS Symbol,
    price.value AS Price,
    System.Timestamp AS EventTime
INTO
    [container1]
FROM
    [stockdata]
WHERE 
    price.value > 30
```

#### **5. Verify Output**
1. Start the Stream Analytics job.
2. Go to your Blob Storage container (`stocks-output`).
3. Confirm that JSON files are being created with filtered data:
   ```json
   {
       "Symbol": "AAPL",
       "Price": 35,
       "EventTime": "2024-12-07T14:00:00Z"
   }
   ```

---
# Follow-up Query:
## Task 2: Enhanced Pipeline (Price > $20)

### Enhancements

#### **Updated Query**
Modify the Stream Analytics job to include additional fields and filter stocks with prices over $20:
```sql
SELECT
    symbol AS Symbol,
    price.value AS Price,
    high - low AS TradeRange,
    volume AS Volume,
    market_Cap.value AS MarketCapValue,
    System.Timestamp AS EventTime
INTO
    [container1]
FROM
    [stockdata]
WHERE
    price.value > 20
```

#### **Fields Explanation**
- **Symbol**: Stock symbol (e.g., `AAPL`).
- **Price**: Current stock price.
- **Trade Range**: Difference between the highest and lowest prices (`high - low`).
- **Volume**: Number of shares traded.
- **Market Cap Value**: Market capitalization value.
- **Event Time**: The timestamp of the event.

---

### Verification Steps

#### **1. Stream Analytics Job Inputs**
- Input: Event Hub (`StockData`).

#### **2. Stream Analytics Job Outputs**
- Output: Blob Storage (`stocks-output`).

#### **3. Verify Output in Blob Storage**
1. Navigate to your Blob Storage container.
2. Confirm the JSON files include all required fields:
   ```json
   {
       "Symbol": "AAPL",
       "Price": 35,
       "TradeRange": 10,
       "Volume": 100,
       "MarketCapValue": 2000000,
       "EventTime": "2024-12-07T14:00:00Z"
   }
   ```

---

## Screenshots
Include the following screenshots:
1. **Event Hub Configuration**:
   - Event Hub namespace and Event Hub details.

  ![Capture2](https://github.com/user-attachments/assets/c589b686-f933-4043-9bf3-2291c88bec51)
  ![Capture8](https://github.com/user-attachments/assets/2f1b5978-46fd-47fb-9281-29f99ef45544)

2. **Data Explorer**:
   - Sample data sent to the Event Hub.

    ![Capture9](https://github.com/user-attachments/assets/74238809-0e3e-48c8-be41-acf5ba9d503a)
   ![Capture10](https://github.com/user-attachments/assets/23cb4be1-34c5-4feb-933c-d06943dbe6ed)

4. **Stream Analytics Job Inputs, Query, and Outputs**:
   - Input configuration.

   - ![Capture12](https://github.com/user-attachments/assets/0ffb2a61-8bda-4fce-9eaf-91ee385ee434)
   - Output configuration.

   - ![Capture11](https://github.com/user-attachments/assets/943aa247-7551-45fc-954b-456136bc9f13)

5. **Blob Storage Verification**:
   - Folder structure and a sample JSON output file.

![Capture4](https://github.com/user-attachments/assets/740d107a-d600-4679-8da0-02a3c0560877)

![Capture16](https://github.com/user-attachments/assets/0d744226-9c2b-4f3a-aeb3-0f74a4ae6394)

## Screenshots (Followup task 2)
Include the following screenshots:
1. **Updated Code**:
![Capture111](https://github.com/user-attachments/assets/8da7dd47-82d5-446b-b97a-48f9ccfa50ad)
![Capture113](https://github.com/user-attachments/assets/782e3adc-f5d9-41c5-80d7-56252bd4943f)
![Capture1112](https://github.com/user-attachments/assets/f8b17c66-c05a-4bcd-86b1-99dbaa3e004c)

---

## Submission
1. Commit the following to your private GitHub repository:
   - `README.md` file with the full documentation.
   - All screenshots.
2. Share the private repository with the instructor (`ramymohamed10`).
3. Provide the GitHub repository link as your answer.

---

If you need further assistance or encounter issues, let me know!
