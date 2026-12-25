# 🎵 Spotify-Inspired Music Player

### 🎧 A Music Player Web Interface Built with HTML & CSS

**A static music player website featuring song cards, audio controls, and a Spotify-inspired interface.**

---

## 📖 Project Overview

The **Spotify-Inspired Music Player** is a frontend web development project built using **HTML5** and **CSS3**.

The project presents a music player interface where users can explore a collection of songs and play locally available audio files using built-in HTML audio controls.

The website includes a navigation bar, a title section, and individual song cards displaying song titles and artist information.

This project demonstrates how HTML and CSS can be used to create a simple music player interface while exploring multimedia integration, page layouts, and web styling.

> 💡 **Educational Project**
>
> This project is inspired by Spotify's music platform and was created for learning frontend web development. It is an independent project and is not affiliated with Spotify.

---

## 🎬 Project Demonstration

Watch the Spotify-Inspired Music Player in action.

The demonstration showcases the music player interface, song cards, navigation layout, and audio playback controls.



https://github.com/user-attachments/assets/9fd96ee1-51c6-41b5-b037-91defc7c5eb0



---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🎵 **Music Player Interface** | Provides a simple interface for playing audio files. |
| 🎧 **Audio Playback** | Uses the HTML `<audio>` element to play supported audio files. |
| 🎚️ **Built-in Audio Controls** | Provides browser-supported play, pause, volume, and playback controls. |
| 💿 **Song Cards** | Displays individual songs in organized cards. |
| 🎤 **Artist Information** | Shows the artist's name below each song title. |
| 🧭 **Navigation Bar** | Displays navigation labels and a Spotify-inspired logo. |
| 🎨 **Custom Styling** | Uses CSS to style the interface and song cards. |
| ⚡ **Lightweight Website** | Runs in a browser without requiring JavaScript or a backend. |

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| 🌐 **HTML5** | Defines the structure and content of the website. |
| 🎨 **CSS3** | Controls the layout, colors, spacing, and visual appearance. |
| 🔊 **HTML Audio** | Provides audio playback through the browser. |

### 🌐 HTML5

HTML is used to create the structure of the music player.

It includes

- Navigation bar
- Website heading
- Song titles
- Artist information
- Song cards
- Audio playback elements

### 🎨 CSS3

CSS is used to control the visual appearance of the website.

It helps style

- Navigation elements
- Background colors
- Text and headings
- Song cards
- Layout and spacing
- Music player interface

### 🔊 HTML Audio Element

The HTML `<audio>` element allows the browser to play audio files.

The `controls` attribute displays the browser's built-in playback controls.

---

## 🖼️ Website Interface

The website is organized into several sections.

### 🧭 Navigation Bar

The navigation bar appears at the top of the website.

It contains

- Spotify-inspired logo
- About Us
- Contact Us
- Pay Us

These navigation items are currently visual placeholders using `#` links.

### 🎵 Header Section

The header introduces the music player with the website title and a short tagline.

### 💿 Music Section

The music section contains individual song cards.

Each card includes

- **Song Title**
- **Artist Name**
- **Audio Player**

Users can interact with the audio controls to play and pause supported local audio files.

---

## ⚙️ How the Music Player Works

The music player uses HTML audio elements and CSS styling.

### 🔄 Working Process

1. The browser loads the HTML file.
2. The HTML defines the navigation bar, heading, and song cards.
3. The browser loads `styles.css` and applies the visual styling.
4. Each song card references an audio file.
5. The user presses the play button on an audio player.
6. The browser plays the associated audio file.
7. The user can pause or control playback using the built-in controls.

The application works locally without a database or backend server.

---

## 💻 Example HTML Audio Structure

Each song card follows a simple structure.

```html
<div class="card">
    <b>Song Title</b>
    <p>Artist Name</p>

    <audio controls>
        <source src="./song.mp3" type="audio/mpeg">
        Your browser does not support audio playback.
    </audio>
</div>
```

### 📝 Element Responsibilities

| Element | Purpose |
|---|---|
| `<div class="card">` | Groups the song information and audio player. |
| `<b>` | Displays the song title in bold. |
| `<p>` | Displays artist information. |
| `<audio>` | Creates the audio player. |
| `controls` | Displays built-in playback controls. |
| `<source>` | Specifies the audio file location. |

---

## 📂 Project Structure

```text
Spotify-Music-Player/
│
├── index.html
├── styles.css
├── spotify image.png
├── Hukum.mp3
├── DIVINE - 3_59 AM.mp3
├── NF - The Search - NFVEVO.mp3
├── BAAZIGAR.mp3
├── Apna Time Aayega.mp3
└── README.md
```

### 📁 File Responsibilities

| File | Description |
|---|---|
| 📄 `index.html` | Contains the music player page structure and audio elements. |
| 🎨 `styles.css` | Contains the website's CSS styling. |
| 🖼️ `spotify image.png` | Displays the logo in the navigation bar. |
| 🎵 `*.mp3` | Contains locally available audio files used by the players. |
| 📝 `README.md` | Documents the project and setup instructions. |

> 💡 **Note**
>
> Keep the referenced files in the correct folder and ensure their filenames match the paths in the HTML.

---

## 🚀 Getting Started

Follow these steps to run the music player locally.

### 📋 Requirements

- A modern web browser
- HTML and CSS project files
- Audio files you have permission to use

### 1️⃣ Download the Project

Download or clone the repository to your computer.

### 2️⃣ Open the Project Folder

Make sure the HTML, CSS, image, and referenced audio files are available in the correct locations.

### 3️⃣ Launch the Website

Open `index.html` in your preferred web browser.

### 4️⃣ Play Music

Choose a song card and click the **Play** button.

The browser's audio controls allow you to manage playback.

> ✅ No additional software, backend server, or database is required to open the page locally.

---

## ➕ Adding a New Song

You can extend the music collection by adding another song card.

### Step 1 — Add an Audio File

Place an audio file you have permission to use in the project folder.

Example filename

```text
my-song.mp3
```

### Step 2 — Add a Song Card

Add the following HTML inside the music section.

```html
<div class="card">
    <b>My Song</b>
    <p>Artist Name</p>

    <audio controls>
        <source src="./my-song.mp3" type="audio/mpeg">
        Your browser does not support audio playback.
    </audio>
</div>
```

### Step 3 — Refresh the Browser

Save the HTML file and refresh the browser to view the new song card.

---

## 🎨 Customization

The project can be customized by editing the HTML and CSS files.

### 🎵 Change Song Information

Update song titles, artist names, and audio file paths in `index.html`.

### 🌈 Change the Color Scheme

Modify the colors in `styles.css` to personalize the interface.

### 💿 Customize Song Cards

Adjust CSS properties such as

- Background colors
- Border radius
- Padding
- Margins
- Text colors
- Font sizes

### 🧭 Update the Navigation Bar

Edit the navigation labels and link destinations in the HTML.

### 🔊 Update Audio Files

Change the `src` attribute inside each `<source>` element to reference a different audio file.

---

## 🔍 Common Issues and Solutions

| Issue | Possible Solution |
|---|---|
| 🎵 **Audio does not play** | Check the audio file path and filename. |
| 🖼️ **Logo does not appear** | Verify that the image file exists at the specified path. |
| 🎨 **CSS is not applied** | Check the `styles.css` filename and stylesheet path. |
| 🔊 **Wrong song plays** | Check the audio source assigned to each song card. |
| 📂 **File not found** | Make sure the referenced files are in the correct folder. |
| 🌐 **Navigation does not open a page** | Replace the placeholder `#` links with actual destinations. |

---

## 🎯 Learning Outcomes

Building this project helped me practice fundamental frontend development concepts.

### 🌐 HTML5

- Structuring web pages
- Organizing content with `div` elements
- Creating navigation elements
- Integrating images
- Using the HTML audio element

### 🎨 CSS3

- Styling web interfaces
- Applying colors and typography
- Managing spacing
- Designing song cards
- Organizing page layouts

### 💻 Frontend Development

- Integrating HTML and CSS
- Working with local media files
- Testing websites in browsers
- Managing project resources
- Creating reusable HTML structures

---

## 🚀 Future Improvements

Possible enhancements for future versions include

- ⏭️ **Next and Previous Buttons** — Add custom track navigation.
- 📜 **Playlist Management** — Allow users to organize songs into playlists.
- 🔍 **Song Search** — Search for songs by title or artist.
- 🎚️ **Custom Player Controls** — Create a personalized playback interface using JavaScript.
- 📱 **Responsive Layout** — Improve the experience across screen sizes.
- 💿 **Album Artwork** — Display cover images alongside song information.
- ⭐ **Favorites** — Allow users to save their favorite songs.
- 🎨 **Visual Animations** — Add subtle transitions and interactive effects.
- 🔊 **Progress Bar** — Create a custom playback progress indicator.

---

## 🔐 Media and Copyright

This project is intended for educational purposes.

Use audio files, images, and other media that you own or have permission to use.

Spotify and its associated branding belong to their respective owners.

---

## 💡 Project Highlights

- **Simple Interface** — Displays music in organized song cards.
- **Audio Integration** — Demonstrates HTML audio playback.
- **Lightweight** — Uses HTML and CSS.
- **Easy to Customize** — Song information and styling can be edited directly.
- **Beginner Friendly** — Demonstrates fundamental frontend development concepts.
- **Local Execution** — Opens directly in a web browser.

---

## 👨‍💻 Author

**Tinesh Bhangale**

**Project** — Spotify-Inspired Music Player

**Technologies** — HTML5 and CSS3

**Domain** — Frontend Web Development

---

## 💜 Thank You

Thank you for exploring my **Spotify-Inspired Music Player**!

This project represents my learning journey in frontend development, multimedia integration, and website design.

⭐ If you find this project useful, consider giving the repository a star.

---

**🎵 Spotify-Inspired Music Player**

*Built with HTML5, CSS3, and a passion for web development.*
