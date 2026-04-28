# Lost & Found App

The Lost & Found App is a Java-based Android app for posting and view lost/found adverts, using local Room persistence. Users can create new adverts and browse all listings in a RecyclerView, where they can open item details and remove entries once resolved.

## Features

## Category Filtering
- Dropdown list allows users to narrow results by category
- Categories include Electronics, Pets, Wallets, Other
- Filtering updates the RecycleView dynamically
- "All Categories" option restores the full feed

## Required Image Upload
- Image selection is manadatory when creating an new advert
- Upload handled using Android content picker flow
- The selected image is preserved in the form before saving
- Image URI persisted in the Room database

## Date/Time Stamp Visibility
- Date and time are captured in advert form using datetime picker
- Each item in the list shows both post type and timestamp
- Timestamp helps users judge how recent listing is from the list view

## SQLite Persistence using Room
- Adverts are stored locally using Room database components (Entity, DAO, Database)
- Data survives app restarts and remains available offline
- Allows users to add new adverts with persistence, read, and remove them
