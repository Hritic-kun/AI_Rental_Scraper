# Rental Scraper 🏠

An AI-powered rental property scraper and recommendation assistant. This project uses web scraping and AI (OpenAI/Gemini) to help users find the best rental properties based on their specific needs.

## Features

- **Automated Web Scraping**: Extracts property listings from popular real estate websites.
- **Smart Filtering**: Uses AI to analyze and filter listings based on user preferences (budget, location, BHK, etc.).
- **Natural Language Recommendations**: Provides concise, formatted recommendations with key property details.
- **Flexible AI Backend**: Supports both OpenAI and Gemini models.

## Setup Instructions

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/Rental_scraper.git
cd Rental_scraper
```

### 2. Install Dependencies
It is recommended to use a virtual environment.
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Configure Environment Variables
Create a `.env` file in the root directory and add your API keys:
```env
GOOGLE_API_KEY=your_google_api_key_here
```

### 4. Run the Scraper
Open the Jupyter notebook to start the assistant:
```bash
jupyter notebook rental_scraper.ipynb
```

## Usage

1.  Open the `rental_scraper.ipynb` notebook.
2.  Update the `website_url` in the final cell with the rental listings page you want to scrape.
3.  Modify the `user_needs` string to specify your requirements.
4.  Run all cells to get tailored recommendations.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
