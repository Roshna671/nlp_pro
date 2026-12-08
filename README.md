# BiasLens

Sentiment analysis and bias detection for news articles. BiasLens analyzes the tone of news coverage in real time and compares how different sources report the same topic, flagging potential editorial bias.

Features
- Real-time sentiment analysis of news articles
- Editorial bias detection across multiple news sources
- Side-by-side comparison of tone between sources
- Results stored in SQLite for history and comparison
- Simple web interface built with HTML

Tech Stack
- **Language:** Python
- **NLP:** <NLTK / TextBlob / VADER / transformers>
- **Backend:** <Flask>
- **Database:** SQLite
- **Frontend:** HTML, CSS

How It Works
1. The user enters an article URL or text (or picks a topic).
2. The text is cleaned and processed with NLP techniques.
3. Sentiment scores are computed for each article.
4. Scores are compared across sources to flag tone differences that may indicate bias.
5. Results are saved to SQLite and displayed on the dashboard.



