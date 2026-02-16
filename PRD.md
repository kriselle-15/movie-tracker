# Product Requirements Document (PRD)

## 1. Product Overview

### Product Name (Working Title)

CineTrack

### Product Vision

To build a portfolio-quality, multi-user public movie tracking platform where users can search for films, track what they have watched or want to watch, rate and like movies, publish comments visible to the community, and explore films by genre — all within a classy purple and black themed interface using elegant typography such as Playfair Display.

### Product Type

Responsive Web Application (Desktop-first, mobile responsive)

### Product Positioning

A modern, stylish alternative to traditional movie tracking platforms, focused on simplicity, elegance, and community interaction.

---

## 2. Goals & Objectives

### Primary Goals

* Enable users to create accounts and participate publicly
* Allow users to search for movies using the TMDB API
* Enable users to:

  * Add movies to "Watched"
  * Add movies to "Want to Watch"
  * Rate movies (1–5 scale)
  * Like movies
  * Comment publicly on movies
  * Edit and delete their comments and ratings
* Provide categorized genre browsing
* Store and display search history with timestamps
* Deliver a clean, classy purple and black UI using Playfair Display or similar serif font

### Success Metrics (KPIs)

* User registrations
* Daily/Monthly active users
* Average movies added per user
* Engagement rate (likes, ratings, comments per movie)
* Repeat visits per user

---

## 3. Target Audience

### Primary Users

* Movie enthusiasts
* Students and young adults
* Users who enjoy tracking media consumption
* Portfolio reviewers (recruiters, universities)

### User Characteristics

* Comfortable using web applications
* Interested in organizing entertainment
* Appreciate aesthetic, premium UI design
* Socially engaged (interested in public interaction)

---

## 4. Problem Statement

Users lack a visually elegant, simple, and community-driven platform to:

* Track watched movies
* Maintain a "Want to Watch" list
* Record personal ratings and thoughts
* Publicly share opinions
* Discover films by genre
* Review search history

Existing platforms are often cluttered, overly complex, or lack modern visual appeal suitable for portfolio-level presentation.

---

## 5. Core Features & Functional Requirements

### 5.1 Authentication (MVP Included)

* User registration (email + password)
* User login/logout
* Secure authentication (JWT or Firebase Auth)
* Each user has a personal profile

---

### 5.2 Movie Search

* Search movies by title
* Powered by TMDB API
* Display results in grid layout
* Store search query with timestamp
* Search history tied to user account
* Option to clear search history

---

### 5.3 Genre Browsing

* Fetch genres from TMDB API
* Display genres as styled clickable buttons
* Clicking a genre loads relevant movies

---

### 5.4 Movie Interaction (Public)

Each movie detail page must allow users to:

* Add to "Watched"
* Add to "Want to Watch"
* Rate movie (1–5 scale)
* Like/Unlike movie
* Add public comment
* Edit their own comments
* Delete their own comments
* Edit/update rating

All comments are publicly visible under the movie.

---

### 5.5 Personal Lists (MVP Included)

#### Watched List

* Displays all movies marked as watched
* Shows user rating
* Option to remove from list

#### Want to Watch List

* Displays all movies marked as want to watch
* Option to move to watched
* Option to remove

---

### 5.6 Search History

* Displays:

  * Search query
  * Timestamp
* Stored per user in database
* User can clear history

---

## 6. UI & Design Requirements

### Theme

* Primary Colors:

  * Black (#0D0D0D or similar)
  * Deep Purple (#6A0DAD / #8000FF accents)
* Elegant gradient accents
* Soft glow effects on hover

### Typography

* Primary Font: Playfair Display (headings)
* Secondary Font: Poppins or Inter (body text)
* Large cinematic headings
* Clean readable body text

### Layout

* Minimal, classy interface
* Card-based movie layout
* Smooth hover animations
* Subtle shadow and glow effects
* Clear section spacing
* Elegant buttons with purple glow

### UX Principles

* Easy navigation
* Clear CTAs
* Responsive layout
* Accessibility-friendly color contrast

---

## 7. Technical Architecture

### Frontend

* React (Vite)
* CSS or Tailwind (optional upgrade)
* Axios for API calls

### Backend (Required for Multi-User)

Option A: Firebase (recommended for MVP)

* Authentication
* Firestore database

Option B: Custom Backend

* Node.js + Express
* MongoDB or PostgreSQL
* JWT authentication

### Database Must Store

* Users
* Watched list
* Want to watch list
* Ratings
* Likes
* Comments
* Search history

### API Integration

* TMDB API
* API key stored securely in .env:
  VITE_TMDB_API_KEY=0431f0cff720c4dd6df18d42e25c3acb
* .env must not be committed to public repositories

---

## 8. User Flow

1. User lands on homepage
2. User signs up or logs in
3. User searches movie or selects genre
4. User views movie details
5. User can:

   * Add to Watched
   * Add to Want to Watch
   * Rate
   * Like
   * Comment
6. Interactions saved to database
7. Comments visible to other users
8. User views personal lists via dashboard

---

## 9. Non-Functional Requirements

* Fast loading times (<2 seconds for search results)
* Secure authentication
* Scalable database structure
* Clean and maintainable code (portfolio-ready)
* Proper component architecture
* Error handling for API failures

---

## 10. Portfolio Considerations

This project should demonstrate:

* Clean component architecture
* Proper state management
* Authentication flow
* CRUD operations (comments, ratings)
* API integration
* Environment variable security
* Responsive UI design
* Professional UI/UX polish

---

## 11. Risks & Considerations

* TMDB API rate limits
* Need for backend hosting
* Data privacy compliance
* Moderation considerations for public comments

---

## 12. MVP Scope (Updated)

Included in MVP:

* Authentication
* Search
* Genre browsing
* Watched list
* Want to Watch list
* Rate
* Like
* Public comments
* Edit/Delete comments
* Search history with timestamp
* Purple & black classy UI
* Playfair Display typography

Excluded from MVP:

* Mobile native app
* Social sharing
* Advanced filtering (year, popularity, etc.)

---

End of Document
