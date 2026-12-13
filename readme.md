# 🎬 MovieHub 🍿

### 🚀 Search. Click. Discover.

**MovieHub** is a sleek, responsive movie search website. Find your next favourite film and explore its story, cast and rating in just a click! ✨ Data comes from the [OMDb API](https://movies-hub-project.vercel.app/).

## 🌐 Live Demo

👉 **Try it here:** `https://movies-hub-project.vercel.app/`

Deployed on **Vercel** ▲. No installation needed, just open the link and search! 🍿

## ✨ Features

- 🔍 Search movies by title
- 🎞️ Result cards with poster, title and year
- 🏠 Default list of titles on the home page (hardcoded)
- 📄 Details page with plot, IMDb rating, director, writer, actors, runtime, genre, language and country
- 🔗 Link to the title on IMDb
- ⏳ Loading indicator and error messages
- 🖼️ Placeholder image when a poster is missing
- 📱 Responsive layout, with a mobile menu on the home page

## 🛠️ Tech Stack

- HTML
- Tailwind CSS (CDN)
- Vanilla JavaScript (`fetch`, `async/await`, DOM manipulation)
- OMDb API

## 📁 Project Structure

```
├── index.html            # Home and search page
├── script.js             # Search, result cards, mobile menu
├── movie-details.html    # Details page
├── movie-details.js      # Loads and shows one title
└── style.css             # Custom styles
```

## ⚙️ How It Works

1. The user submits a search.
2. `script.js` calls the API with the `s` parameter and shows the results as cards.
3. Clicking a card opens `movie-details.html?id=<imdbID>`.
4. `movie-details.js` reads the ID from the URL, calls the API with the `i` parameter and shows the details.

## 🚀 Run Locally

1. Clone or download the project.
2. Open the project folder in VS Code.
3. Open `index.html` in a browser, or right-click it and choose **Open with Live Server** (needs the Live Server extension).

An internet connection is required. To use your own API key, get one from OMDb and replace the `apikey` value in both JavaScript files.

## ▲ Deploy on Vercel

1. Push the project to GitHub.
2. Sign in to Vercel and choose **Add New → Project**.
3. Import the repository.
4. Keep the framework preset as **Other**. No build command is needed.
5. Click **Deploy** and copy your live link. 🎉

## 🔮 Future Improvements

- Move the API key to a backend
- Escape API data before inserting it with `innerHTML`
- Add pagination for search results
- Build the About and Contact sections

## 👨‍💻 Author

**Sunny Kumar**

---

⭐ If you like this project, give it a star! 🚀