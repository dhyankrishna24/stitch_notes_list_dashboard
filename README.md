# Keep Clone - Notes Dashboard

A beautiful, responsive, and functional Google Keep clone built with HTML, Tailwind CSS, and Vanilla JavaScript. This application allows you to manage your notes, lists, and ideas with a clean and modern interface.

## 🚀 Features

- **Create & Edit Notes**: Rich text editing support with title, body, and checklists.
- **Organization**: 
  - Pin important notes to the top.
  - Color-code notes for better visual organization.
  - Archive notes you don't need immediately.
  - Move deleted notes to Trash.
- **Labels**: Organize notes with custom labels.
- **Dark/Light Mode**: Fully supported theme toggling with persistence.
- **Responsive Design**: Works seamlessly on desktop and mobile devices.
- **Local Storage**: All data is saved locally in your browser - no account or backend required.
- **Masonry Layout**: Dynamic grid layout that adjusts to your content.

## 📂 Project Structure

- **`notes_list_dashboard/`**: The main dashboard showing all your notes.
- **`note_editor/`**: The interface for creating and editing individual notes.
- **`labels_management/`**: Manage your custom labels.
- **`archive_and_trash/`**: View archived and deleted notes.
- **`settings/`**: Application settings and preferences.

## 🛠️ Technologies Used

- **HTML5**
- **Tailwind CSS** (via CDN)
- **Vanilla JavaScript**
- **Material Symbols** (Google Fonts)
- **Inter Font**

## 🚦 How to Run

Since this is a static web application, you don't need to install any dependencies or run a server.

1. Clone or download the repository.
2. Navigate to the `notes_list_dashboard` folder.
3. Open `code.html` in your web browser.

## 📝 Usage Guide

1. **Adding a Note**: Click the "Take a note..." bar or the "+" button to open the editor.
2. **Editing**: Click on any note card to edit its content.
3. **Pinning**: Use the pin icon in the editor or on the note card to pin it to the top.
4. **Theming**: Click the sun/moon icon in the header to toggle between light and dark modes.
5. **Navigation**: Use the sidebar or header icons to navigate between Notes, Archive, Trash, and Settings.

## 💾 Data Persistence

This application uses the browser's `localStorage` to save your notes. Your data will persist even if you close the browser, but clearing your browser cache will remove your notes.
