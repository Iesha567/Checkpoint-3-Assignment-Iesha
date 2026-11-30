# Checkpoint-3-Assignment-Iesha

A MD document within the repo that outlines your final technical architecture for your app, including 

Brief description of the app's purpose, function and intended audience  

Purpose: Reimagine sending a personal letter as an immersive digital experience, rather than a standard email or text message.
Function: A sender signs in, chooses who the letter is for, selects the elements to include, completes a guided letter-writing experience, enters the recipient's email address and sends the immersive experience ( letter ).
Recipient experience: The recipient gets an email with a private link. The link opens the live letter on the website. An animated envelope opens to reveal the written message and selected media.
Intended audience: People who want to create a thoughtful digital letter for a partner, friend, family member, someone they miss, or themselves.
Main idea: The written letter stays at the centre. Images, videos, doodles, music, links and interactive surprises make the letter more personal and creative. Essentially a montage of digital elements and features dedicated and personalised to someone which they can experience rather than observe independently. 

The proposed technology stack and application architecture 

Frontend – SvelteKit/Svelte: Sign-in, guided letter builder, conditional form sections, preview, sender archive and recipient-facing letter.
Backend – Node.js/Express: Authentication, validation, saving and retrieving letters, media-upload requests, private-link access and email sending.
Database – MongoDB Atlas with Mongoose: User accounts, letter details, selected elements and ordered content blocks.
Music – Spotify Embeds/iFrame API: Display a track or playlist from a Spotify URL inside the live letter.
Animation – GSAP: Timelines for envelope opening and closing; ScrollTrigger for scroll-led transitions; Flip to investigate transitions between the envelope and letter layouts.
Media – Cloudinary: Store uploaded images and, if included in the MVP, short videos. Save returned media URLs and metadata in MongoDB.
Voice notes – MediaRecorder API: Possible extension for recording short audio messages in the browser.
Doodles and games: Build simple doodle/sticker and quiz or hidden-message components in Svelte.
Media – Cloudinary: Store uploaded images and, if included in the MVP, short videos. Save returned media URLs and metadata in MongoDB.

Application arc - flowchart 

UI/IX design considerations 


Major features and MVP 

Anticipated challenges and technical obstacles 

Experiments you have undertaken with techniques and API's 

Learning points from your independent study 
