Welcome to the generaNarrative wiki!

The idea is to create a fully AI-made animated series. The concept is a fusion between Spongebob on YouTube and the system of agents in a village (https://betterprogramming.pub/implement-generative-agent-with-local-llm-guidance-and-langchain-full-features-fa57655f3de1) to realize a genuine evolution over time.

The graphics would be done in anime style, possibly based on existing content and controlnets for consistency, and to enable a wide variety of scenes without many generation bugs.

This project will comprise several parts:

Story Generator:
We need to create a structure for different elements such as characters with their characteristics (gender, job, ...) and they can evolve through API calls made by GPT. We need to think through this, but we can consider:

Locations/Scenes: name, description, characters (and their roles like resident, worker, etc.), images, 3D scenes, APIs, ...
This defines the location templates to be used for the graphics of the scene, what will happen in the scene, and the characters that are part of it. GPT will take care, with the selected scene (either by AI or some static method?), of generating an interesting scenario for the scene using the elements at hand (which are up-to-date).
There could be changes, like someone getting fired and finding a job in another building, or even people having a child, ...

Characters: name, images (bases on which to base via controlnet), voice, description, API (for job change and others)

Over time, I could add scenes, APIs, and others or even control the story by adding specific content (suggest a scene to be created by recommending this when generating a scene from a location, character, or other) and creating characters, for example.

We could even have a website where people could vote for new characters or other things, or even base this on the subreddit.

Ultimately, we could even have a GPT that automatically checks the subreddit every X days and looks at the top posts to try to change the story, create characters, establish relationships, etc. The weebs would love this.

Image Generator:
We need to generate images, and possibly even animate them one day if it's possible, for the scenes.
We should decompose the scenes into several shots separated by dialogues (but two dialogues could possibly be on the same shot?).
For this, we will need to use resources at our disposal such as the controlnet referenced scenes, the referenced characters and possibly even 3D renders with good camera angles, etc.
The ultimate goal would be to dynamically generate 3D shots to be used as CN depth, using a hard-coded generation script (which characters should be in the shot, where it is located,...) and masks, to make dedicated passes for each character. Something similar to what is done in ComfyUI, where we can define bounding boxes for generation (thus for each character we will have their bounding box, and we would generate an img2img from the base image with the reference controlnet, etc. to make the character perfect. It would also help to make only this character talk, etc. rather than with a global generation).

ELEMENTS TO CREATE:
Scene Generator: (DB ~> scene, with description of what happens)

Dialogue Generator: (scene ~> dialogue, with each character, what they say, what they do, and the API calls (which affect the DB and may not come from characters, like from the system?)

Shot Generator: (dialogue -> for each line of dialogue, we use a static system to generate the shot info such as the scene, the camera location, etc... It outputs the images to put as controlnet)

Image Generator: with this shot data format, we generate the final images by making several passes of ComfyUI using the right controlnet and prompt.

Video Generator: generates dialogues, sound effects and puts them on the images to produce the video.

Streamer: loads the shots and strings them together for streaming.
