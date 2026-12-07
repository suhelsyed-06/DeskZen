# DeskZen

**Work Smart. Rest Right. Feel Better.**

DeskZen is a lightweight, browser-based work-break and wellness timer
designed to encourage healthier habits during desk work. It combines
configurable work sessions, eye-rest reminders, standing breaks, stretch
guidance, browser notifications, and daily activity statistics in one
simple interface.

## Features

-   **Custom work intervals** --- Set work sessions from 10 to 60
    minutes.
-   **Eye-rest reminders** --- Configure short eye breaks from 10 to 60
    seconds, inspired by the 20-20-20 rule.
-   **Standing reminders** --- Choose a standing reminder interval from
    30 to 120 minutes.
-   **Guided breaks** --- Follow prompts for looking into the distance,
    walking, and simple stretches.
-   **Browser notifications** --- Request permission to receive
    notifications when a break begins.
-   **Session progress** --- View completed work blocks and break
    progress.
-   **Daily statistics** --- Track eye breaks, standing breaks, and
    completed work blocks for the current day.
-   **Saved preferences** --- Work, eye-break, and standing intervals
    are stored in browser local storage.

## Getting Started

DeskZen is a static web page and does not require a build process or
package installation.

1.  Download or clone this project.
2.  Open `index.html` in a modern web browser.
3.  Adjust the work, eye-break, and standing intervals to suit your
    routine.
4.  Select **Start** to begin your session.
5.  Allow browser notifications if you want desktop reminders.

> Browser notifications require permission and may behave differently
> depending on the browser and how the page is opened.

## How It Works

1.  The timer starts with a work session using your selected work
    interval.
2.  When the work session ends, DeskZen starts an eye-rest break and
    displays a short reminder.
3.  After the configured number of work cycles, DeskZen schedules a
    standing break with a short walking and stretching guide.
4.  Completing a break returns the timer to the next work session.
5.  The dashboard updates daily counts and session progress as you
    complete work blocks and breaks.

## Settings

  Setting                         Available range      Default
  ------------------------- --------------------- ------------
  Work interval                    10--60 minutes   20 minutes
  Eye-break duration               10--60 seconds   20 seconds
  Standing interval               30--120 minutes   60 minutes
  Standing break duration     Fixed at 90 seconds   90 seconds

## Stretch and Wellness Guidance

DeskZen includes simple prompts for:

-   **Eye care:** Look at a distant object for the duration of the eye
    break.
-   **Neck:** Gently tilt your head from side to side.
-   **Shoulders:** Slowly roll your shoulders and stretch your arms
    overhead.
-   **Back and waist:** Stand, move gently, and lightly rotate your
    torso.

These prompts are general wellness reminders, not medical advice. Move
within a comfortable range and stop if an activity causes pain.

## Data and Privacy

DeskZen stores timer preferences and daily statistics in the browser's
`localStorage` on the device being used. The current implementation does
not include an account system or a remote database. Clearing the
browser's site data may remove these saved preferences and statistics.

## Built With

-   HTML
-   Tailwind CSS (loaded from its CDN)
-   Vanilla JavaScript
-   Browser Notifications API
-   Browser `localStorage`

## Project Structure

``` text
DeskZen/
└── index.html
```

## Customization

You can customize the app by editing `index.html`:

-   Change the default intervals and allowed slider ranges.
-   Update the break and stretch guidance text.
-   Adjust the colors, layout, and animations.
-   Modify notification messages and progress indicators.

## Limitations

-   The timer runs while the page is open; it is not a background
    service.
-   Notifications depend on browser support and user permission.
-   Preferences and statistics are stored locally in the current
    browser.
-   There is no cloud synchronization or cross-device account support in
    the current version.

## License

No license is specified in the current project. Add a `LICENSE` file
before distributing or reusing the project if you want to grant others
explicit usage rights.


LIVE DOME **https://deskzen-app.lovable.app**
