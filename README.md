# Checkpoint-3-Assignment-Iesha


Brief description of the app's purpose, function and intended audience  

- Purpose: Reimagine sending a personal letter as an immersive digital experience, rather than a standard email or text message.
- Function: A sender signs in, chooses who the letter is for, selects the elements to include, completes a guided letter-writing experience, enters the recipient's email address and sends the immersive experience ( letter ).
- Recipient experience: The recipient gets an email with a private link. The link opens the live letter on the website. An animated envelope opens to reveal the written message and selected media.
- Intended audience: People who want to create a thoughtful digital letter for a partner, friend, family member, someone they miss, or themselves.
- Main idea: The written letter stays at the centre. Images, videos, doodles, music, links and interactive surprises make the letter more personal and creative. Essentially a montage of digital elements and features dedicated and personalised to someone which they can experience rather than observe independently. 

The proposed technology stack and application architecture 

- Frontend – SvelteKit/Svelte: Sign-in, guided letter builder, conditional form sections, preview, sender archive and recipient-facing letter.
- Backend – Node.js/Express: Authentication, validation, saving and retrieving letters, media-upload requests, private-link access and email sending.
- Database – MongoDB Atlas with Mongoose: User accounts, letter details, selected elements and ordered content blocks.
- Music – Spotify Embeds/iFrame API: Display a track or playlist from a Spotify URL inside the live letter.
- Animation – GSAP: Timelines for envelope opening and closing; ScrollTrigger for scroll-led transitions, Flip to investigate transitions between the envelope and letter layouts.
- Media – Cloudinary: Store uploaded images and, if included in the MVP, short videos. Save returned media URLs and metadata in MongoDB.
- Voice notes – MediaRecorder API: Possible extension for recording short audio messages in the browser.
- Doodles and games: Build simple doodle/sticker and quiz or hidden-message components in Svelte.
- Media – Cloudinary: Store uploaded images and, if included in the MVP, short videos. Save returned media URLs and metadata in MongoDB.

Application 
- The application will follow a straightforward user journey:
- User visits the homepage.
- User selects the option to create a letter.
- User chooses a recipient or letter category.
- User writes and personalises their letter.
- User previews and seals the letter.
- User saves the letter to their personal archive.
The frontend communicates with the backend through API requests, which interact with MongoDB to store and retrieve letter data.

UI/IX design considerations 
The design will focus on simplicity, accessibility and an intuitive user experience. A minimal, editorial visual style will create a personal and reflective atmosphere.
Key considerations include:
- Responsive design across desktop and mobile.
- Clear navigation and accessible controls.
- Readable typography and appropriate colour contrast.
- Consistent layouts and visual components.
- Simple and distraction-free writing interfaces.
- Figma will be used to develop wireframes and high-fidelity interface designs.

Major features and MVP 
The main features will include:
-Creating and editing digital letters.
- Selecting letter recipients or categories.
- Personalising letters.
- Previewing and sealing letters.
- Saving letters to a personal archive.

Anticipated challenges and technical obstacles 
- Managing user input and form validation.
- Ensuring responsive layouts across different devices.
- Handling API requests and potential errors.
- Maintaining data security and protecting personal content.

Experiments you have undertaken with techniques and API's 

- Initial experimentation will involve developing components using Svelte, testing API communication through Express and exploring MongoDB integration using Mongoose.

- Additional experiments will investigate CSS animations and transitions for the letter-sealing experience, alongside responsive design techniques.

Learning points from your independent study 
- Independent study has helped develop my understanding of full-stack web development, particularly the relationship between frontend interfaces, backend services and database persistence.

- Further esearch and experimentation will strengthen my knowledge of SvelteKit, Node.js, Express, MongoDB and API communication. I have also explored UI/UX principles, responsive design and interactive web experiences in previous modules. 

These skills will inform the development of The Unsent Letter and support the implementation of a functional, accessible and engaging creative web application.
