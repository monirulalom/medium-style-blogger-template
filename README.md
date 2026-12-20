# Medium-Style Blogger Template

A clean, editorial Blogger XML theme inspired by Medium.com, featuring a distraction-free reading layout, responsive two-column feed, dark mode toggle, reading progress bar, estimated reading time, local reading list (bookmarks), and interactive clap/share actions.

## Live Demo

- **Demo Site**: [medium-style-template-demo.blogspot.com](https://medium-style-template-demo.blogspot.com/)

![Medium-Style Blogger Template Screenshot](screenshot.png)

## Installation

1. Open your **Blogger Dashboard** and go to **Theme**.
2. Click the dropdown arrow next to **Customize** and select **Backup** (recommended, to save your current theme).
3. Click the dropdown arrow again and select **Restore** -> **Upload**.
4. Choose `medium-blogger-template.xml`.

## Importing Demo Content

To populate an empty blog for showcasing the template:

1. In your **Blogger Dashboard**, go to **Settings** -> **Manage blog** -> **Import content**.
2. Upload `demo-content-import.xml` (ensure **Automatically publish all imported posts and pages** is checked).
3. This imports 12 sample editorial posts (with featured images, labels, code blocks, and quotes) plus `About` and `Contact` pages.

## Features Included

- **Medium-Inspired Typography**: Uses `Source Serif 4` for article body text and `Inter` for UI, headings, and metadata.
- **Two-Column Homepage Feed**:
  - Left column (`680px`): Story cards with author avatar, date, title, 2-line excerpt, primary topic pill, bookmark button, and right-aligned thumbnail.
  - Right sidebar (`340px`, sticky): **Staff Picks** (`PopularPosts`), **Recommended Topics** (`Label` cloud), and a persistent **Reading List** powered by `localStorage`.
- **Editorial Article View**:
  - Top reading progress bar.
  - Automatic reading time calculation.
  - Interactive Clap counter (`localStorage`), Bookmark toggle, and Share button (Web Share API / Copy Link).
  - Styled blockquotes, code blocks, author bio card, and Blogger threaded comments.
- **Dark Mode**: Built-in light/dark toggle in the header, persisted across visits.
- **Theme Designer Support**: Customize background, text, muted text, accent (`#1a8917`), surface, and border colors directly in Blogger's **Customize** panel.

## Layout & Widget Setup

After uploading, go to **Layout** in your Blogger Dashboard to configure:
- **Navigation (`PageList1`)**: Select which static pages appear in the top header bar.
- **Staff Picks (`PopularPosts1`)**: Configure timeframe and number of featured posts in the sidebar.
- **Recommended topics (`Label1`)**: Choose which labels/categories appear in the topic cloud.

## Author

- **Website**: [monirulalom.com](https://monirulalom.com)
