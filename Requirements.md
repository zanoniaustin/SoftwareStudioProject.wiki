## Project: Pokémon Card Hub (PokéHub?) - Frontend Development Requirements

### 1. High-Level Vision

Build a responsive, single-page web application (SPA) using **React/JS** called **Pokémon Card Hub**. The application will serve as a tool for Pokémon TCG collectors to identify cards using image recognition, search a comprehensive database of cards, and manage their personal collection.

### 2. Core Application Views & Features

The application will be structured around several key user-facing views or "pages."

#### **2.1 User Authentication**
Users must be able to create an account and log in to manage their personal collection.
* **Registration View:** A simple form for new users to create an account (e.g., username, email, password).
* **Login View:** A form for existing users to sign in.
* **Navigation Bar:** The main navigation should dynamically display "Login" and "Register" for logged-out users, and "My Pokédex" and "Logout" for logged-in users.

#### **2.2 Main Dashboard / Homepage**
This is the primary landing page for all users, inspired by the provided UI mockup.
* **Card Identification Module:** An area where a user can upload a photo of a Pokémon card.
    * Must support both a "Choose File" button and a drag-and-drop interface.
    * Should display a loading state while the backend processes the image.
* **Card Database Module:** An area for searching the global database.
    * Include a search bar for inputting card name, set, etc.
    * Provide filter controls for **Set/Series** and **Rarity**.
    * A "Search Database" button will navigate the user to the full database search results view.
* **Recent Cards Section:** Display a gallery of recently identified or viewed cards, showing the card image, name, set/number, and an estimated price.

#### **2.3 Card Identification Results View**
After a user uploads an image and the backend identifies the card, the UI must display a results page.
* Display the user's uploaded image alongside the official card data returned from the backend (card image, name, set, number, rarity).
* Show the estimated market price or a link to a pricing site (e.g., eBay, TCGplayer).
* Provide a clear call-to-action button: "**Add to My Pokédex**."

#### **2.4 Global Card Database View**
This view is for Browse and searching the entire Pokémon TCG database.
* Feature robust **search and filter** functionality (by name, set, rarity, Pokémon type, etc.).
* Display search results in a clean, scrollable grid or list format.
* Each card in the results must have a visible "**Add to My Pokédex**" button. For logged-out users, this button can be disabled or prompt them to log in.

#### **2.5 "My Pokédex" - The User's Personal Collection View**
This view is the user's private, persistent collection, accessible only when logged in.
* **Collection Display:** Show all cards the user has added in a gallery or list format.
* **Search and Filter:** The user's personal collection must be searchable and filterable, allowing them to easily find cards they own.
* **Card Details:** Each card entry must display key information, including:
    * Card Name & Image
    * Set & Number
    * **Quantity:** The user must be able to specify and edit the quantity of each card they own.
    * The user's own uploaded photo of the card (if added via the identification feature).
    * If no personal photo has been uploaded for a card, an "Add Photo" button should be visible, which directs the user to the Card Identification view to upload an image for that specific card.
* **Collection Management:** Users must be able to edit the **quantity** of a card or **remove** it from their collection entirely.

### 3. General UI/UX Principles
* **Single-Page Application (SPA):** The application should feel fast and fluid, with view changes handled by React without full-page reloads.
* **Visual Design:** Adhere to the clean, modern aesthetic presented in the UI mockup (`image_473d17.jpg`), utilizing its color scheme and layout as a primary reference.
* **Responsiveness:** All views must be fully responsive and functional on both desktop and mobile devices.
* **State Management:** Use appropriate state management to handle user authentication status and collection data across all components.

### 4. Future "Stretch" Goals (Out of Scope for Initial Version)
To showcase future potential, keep the following feature in mind for later implementation:
* **PSA Grade Analysis:** After a card is identified, analyze the user's uploaded photo to provide a speculative condition assessment or PSA grade estimate. This grade could be stored as an attribute within the user's collection.
* **Community & Social Features:** Expand the site into a social platform where users can opt-in to make their collections public for others to view. This could be expanded to include a direct messaging system between users or a public forum/board for community discussion and trading.