# GreenLand – Blockchain-Backed Agriculture Asset Management

GreenLand is a web-based agriculture land management portal designed to make land transactions more transparent and secure. It provides separate workflows for buyers and sellers, with transaction verification, IPFS transaction references, and AI-assisted transaction status checks.

## Features

- **Buyer and seller registration/login** – Separate account access and portals for buyers and sellers.
- **Land transaction requests** – Buyers can upload a raw land transaction CSV file and submit it for verification.
- **AI-assisted verification status** – Displays the detected transaction status (for example, Non-Fraud) for submitted requests.
- **IPFS transaction references** – Displays an IPFS transaction hashcode with each request.
- **Buyer request tracking** – Buyers can view submitted requests, dates, verification results, and seller decisions.
- **Seller request management** – Sellers can review pending requests and accept or reject them.
- **Web-based dashboard** – Dedicated buyer and seller views with an agriculture-themed interface.

## Technologies

- **Python / Django** – Web application and local development server.
- **HTML, CSS and JavaScript** – Web interface and user interactions.
- **CSV** – Input format shown for land transaction data.
- **IPFS** – Transaction hash references.
- **AI / machine learning** – Transaction status detection.

## How to Run

1. **Clone the repository**

   ```bash
   git clone https://github.com/makireddikumari5-web/Secure-Land-Registration.git
   cd Secure-Land-Registration
   ```

2. **Create and activate a virtual environment**

   ```bash
   python -m venv venv
   ```

   Windows:

   ```bash
   venv\\Scripts\\activate
   ```

   macOS / Linux:

   ```bash
   source venv/bin/activate
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Apply database migrations**

   ```bash
   python manage.py migrate
   ```

5. **Start the development server**

   ```bash
   python manage.py runserver
   ```

6. **Open the application**

   Visit [http://127.0.0.1:8000/](http://127.0.0.1:8000/) in your browser.

> **Note:** These are standard Django run steps. Blockchain, IPFS, and AI services may need additional configuration depending on the project setup.

## Project Demo Video

▶ [Watch GreenLand Project Demo](https://youtu.be/sXs9UjDiqwU)

## Author

**Kumari Makireddi**
