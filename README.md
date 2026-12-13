# GreenLand – Blockchain-Backed Agriculture Asset Management

GreenLand is a web-based agriculture land management portal designed to make land transactions more transparent and secure. It provides separate workflows for buyers and sellers, with transaction verification, IPFS transaction references, and AI-assisted transaction status checks.

## Features

- **Buyer and seller registration/login** – Separate account access and portals for buyers and sellers.
- **Land transaction requests** – Buyers can upload a raw land transaction CSV file and submit it for verification.
- **AI-assisted verification status** – Displays the detected transaction status (for example, Non-Fraud) for submitted requests.
- **IPFS transaction references** – Displays an IPFS transaction hashcode with each request.
- **Buyer request tracking** – Buyers can view submitted requests, dates, verification results, and seller decisions.
- **Seller request management** – Sellers can review pending requests and accept or reject them.
- **Web-based dashboard** – Dedicated buyer and seller views with a responsive, agriculture-themed interface.

## Technologies

The following technologies are identifiable from the application shown in the demo. Confirm the exact packages and versions against the project files before publishing them as a definitive dependency list.

- **Python / Django** – The application is demonstrated on a local Django-style development server (`127.0.0.1:8000`).
- **HTML, CSS and JavaScript** – Web interface and user interactions.
- **CSV** – Input format shown for land transaction data.
- **IPFS** – Transaction hash references are displayed in the portals.
- **AI / machine learning** – Transaction status detection is presented as an AI-assisted feature.

## How to Run

1. **Clone the repository**

   ```bash
   git clone <YOUR_REPOSITORY_URL>
   cd <YOUR_PROJECT_FOLDER>
   ```

2. **Create and activate a virtual environment**

   ```bash
   python -m venv venv
   ```

   Windows:

   ```bash
   venv\Scripts\activate
   ```

   macOS / Linux:

   ```bash
   source venv/bin/activate
   ```

3. **Install dependencies**

   If the project includes a `requirements.txt` file:

   ```bash
   pip install -r requirements.txt
   ```

   If it does not, install the dependencies listed by the project and its Django configuration.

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

> **Note:** These are standard Django run steps based on the local server shown in the demo. The video does not reveal the repository structure, exact dependency versions, database configuration, or setup for the AI/IPFS services. Update this section if your project uses additional configuration, environment variables, or separate services.
