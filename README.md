# SoundSteps — Accessible Learning Web Player

SoundSteps is an audio-first educational web player designed for visually impaired and low-vision children. It provides simple controls, keyboard navigation, spoken feedback, and a high-contrast interface so learners can use the player without depending on a mouse or visual interaction.

## Features

- Audio-first learning experience
- Play and pause lessons
- Rewind 10 seconds
- Skip forward 10 seconds
- Previous and next lesson navigation
- Adjustable volume
- Keyboard-only operation
- Voice announcements using the browser Speech Synthesis API
- Screen-reader-friendly labels and live announcements
- High-contrast, large controls
- Responsive design for desktop and mobile
- Reduced-motion-friendly design
- Skip link for keyboard users
- Clear focus indicators

## Keyboard Controls

| Key | Action |
|---|---|
| `Space` | Start or pause the lesson |
| `←` | Move backward 10 seconds |
| `→` | Move forward 10 seconds |
| `↑` | Increase sound level |
| `↓` | Decrease sound level |
| `N` | Go to the following lesson |
| `P` | Go to the earlier lesson |

## Project Structure

```text
soundsteps/
├── index.html
└── README.md
```

The application is currently implemented as a single HTML file containing the HTML structure, CSS styling, and JavaScript functionality.

## How to Run

### Using VS Code

1. Open the project folder in VS Code.
2. Open `index.html`.
3. Install the **Live Server** extension if it is not already installed.
4. Right-click `index.html`.
5. Select **Open with Live Server**.
6. The application will open in your browser.

You can also open `index.html` directly in a modern browser.

## Accessibility Approach

The player is designed around accessibility rather than adding accessibility as an afterthought.

### Keyboard accessibility

All important playback actions can be performed using the keyboard. This allows a learner to operate the player without a mouse.

### Audio feedback

The browser's `SpeechSynthesis` API is used to announce important actions such as:

- Current lesson selection
- Playback started or paused
- Seeking position
- Volume changes
- End of a lesson

### Screen reader support

Semantic buttons, labels, `aria-current`, `aria-pressed`, `aria-valuetext`, and an `aria-live` feedback region are used to communicate interface state to assistive technologies.

### Low-vision support

The interface uses:

- Large interactive controls
- Strong text/background contrast
- Clear focus outlines
- Simple layouts
- Large readable text
- Responsive design

## Technologies Used

- HTML5
- CSS3
- JavaScript
- HTML5 Audio API
- Web Speech API
- ARIA accessibility attributes

No framework or external JavaScript library is required.

## Audio

The demo contains sample remote audio URLs. For a production educational platform, replace these URLs with your own educational audio files hosted by your application or CDN.

The lesson data is stored in the JavaScript `lessons` array:

```javascript
const lessons = [
  {
    title: "Understanding Fractions",
    desc: "Discover how a whole can be divided into equal parts.",
    src: "your-audio-file.mp3"
  }
];
```

## Future Improvements

Possible improvements for a production version include:

- User accounts and learner profiles
- Saving playback position
- Progress tracking
- Downloadable lessons for offline use
- More educational subjects
- Adjustable speech speed
- Multiple language support
- Captions and transcripts
- Voice-controlled navigation
- Parent/teacher dashboard
- Cloud-based lesson management
- Better audio error handling and loading states

## Why This Project?

The goal is to make digital learning more inclusive. Instead of designing a conventional visual media player and adding accessibility later, SoundSteps puts audio, keyboard navigation, and assistive technology at the center of the experience.

This approach can help children with visual impairments independently navigate educational content while still providing a clear visual interface for children with partial vision.

## License

This project is intended as an educational/demo project. Replace the sample audio assets and add an appropriate license before using it commercially.
