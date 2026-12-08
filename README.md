# The-1984-Macintosh-Documentary
1984 Macintosh Documentary
Live site: https://ameadows22.github.io/1984-Tech/
An interactive documentary that rebuilds the original Macintosh 128K in the browser. Simulators like Infinite Mac already let you run classic Mac software online. This project takes a different approach. It recreates the machine itself, from switching it on to inserting a floppy disk, and pairs that hands-on experience with the history behind the Macintosh and the design ideas it introduced.


Concept and Intended Audience
The project is for anyone curious about why Apple's 1984 design still shapes the screens we use today. No technical background is needed. Instead of reading about the desktop metaphor, visitors use it: they open windows, browse files, drag documents to the Trash, and play with the Calculator and Puzzle. Four floppy disks act as chapters (Welcome, Critical Design, Accessibility, and Design & Power), so the history is discovered by exploring rather than scrolling.

Three Primary Interactions
1. Insert the disk and power on
- What the user does: Drags a floppy disk onto the drive slot, then clicks the screen.
- What happens: The insert sound plays, then the startup chime, the disk-loading animation, the welcome banner, and finally the desktop with the disk's window open.
- Why: It follows the order of real hardware, so users learn the machine the way people did in 1984.
  
2. Press and hold to eject
- What the user does: Presses and holds the disk in the slot for two seconds, then drags it out.
- What happens: The slot glows as the hold builds, the disk pops out with a sound, and the screen returns to waiting for a disk.
- Why: The delay makes ejecting feel physical, and it is how the user switches chapters.

3. Guided exploration
- What the user does: Opens files, menus, and desk accessories, and watches the Discoveries counter.
- What happens: The instruction box updates after each step. If the user stalls for 9 seconds, it offers a hint. The counter tracks 30 discoverable items, including Easter eggs such as entering 1984 in the Calculator.
- Why: People can explore freely without getting lost, and the counter gives them a clear goal.


Technologies and Tools
- HTML, CSS, and vanilla JavaScript in a single index.html (no frameworks or libraries)
- Pointer Events API for dragging disks, windows, and files with mouse or touch
CSS animations and the Web Animations API for the boot sequence, slot glow, and "zoom rect" window effects
- HTML audio for sound effects
- localStorage to keep Note Pad text between visits
- Visual Studio Code for development, GitHub and GitHub Pages for hosting

  
Responsive Design Approach
- On narrow screens the disk tray wraps under the Mac instead of shrinking beside it.
- The Mac body is fluid (width: 100% up to a 600px maximum) and the screen keeps a 4:3 aspect ratio.
- Sizes use min() and clamp() so disks and text scale smoothly.
- Below 640px, the tray, margins, and intro screen are re-tuned for phones.
- Everything stays inside its container, so nothing scatters or goes off screen.
- Pointer events make drag interactions work with a mouse or a finger, and touch devices get larger tap targets in menus.

  
Accessibility Considerations
- The Macintosh screen is keyboard focusable. Space or Enter powers it on.
- Each floppy disk is focusable. Enter inserts it, so the first interaction works without dragging.
- The intro can be advanced with Space, Enter, or the right arrow, and it has a Skip intro button.
- The instruction box is an aria-live region, so progress updates are announced to screen readers.
- Images have descriptive alt text, and decorative images use empty alt text.
- Visible focus outlines appear on the disks.
- Users who prefer reduced motion get the boot, intro, and window animations switched off or shortened.
- Text uses high contrast color pairs, such as black on white in the Mac windows.
- Known limitations: the simulated menu bar and press-and-hold eject are pointer-based, and the interface is not yet fully operable by keyboard. Improving this is planned future work.


Credits and Sources
Research and references
- BetaWiki, MacOS: https://betawiki.net/wiki/MacOS
- First Versions, Apple Mac OS: https://www.firstversions.com/2016/03/apple-mac-os.html
- EBSCO Research Starters, Introduction to the Apple Macintosh: https://www.ebsco.com/research-starters/computer-science/introduction-apple-macintosh/
- O.H. 42Fifty, The Rise of Apple Inc.: https://oh42fifty.org/2019/01/29/the-rise-of-apple-inc/
- Infinite Mac: https://infinitemac.org/
- Apple, Macintosh Human Interface Guidelines (1992): - https://vintageapple.org/inside_r/pdf/Human_Interface_Guidelines_1992.pdf
- Interface Experience, Apple Macintosh Plus: https://interface-experience.org/objects/apple-macintosh-plus/
- emaculation.com forum thread: https://www.emaculation.com/forum/viewtopic.php?t=9742

Video sources
- https://youtu.be/1tQ5XwvjPmA
- https://www.youtube.com/watch?v=wlolwhUPh3w
- https://youtu.be/r119c4PIJGI
  
Assets
- Startup chime (macintosh_128k_chime.mp3): [source]
- Disk insert and eject sounds (insertdisk.wav, takeoutdisk.mp3)

AI Use Note
I use Claude and Gemini to help me with the layout and to come up with the container wrapping for my elements, like the floppy disk and the Mac in general. I also used JavaScript to handle the looping, as well as the click-and-drag functionality and animations.
