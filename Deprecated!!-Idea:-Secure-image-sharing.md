**Objective:**  
1. The image should only be accessible by the sender and receiver.
2. Although the image will be sent to the user via server, the image can't be read by "man in the middle" and even by the server.

**Proposed solution:**  
1. Alice selects an image.  
2. Using canvas, Alice creates small pieces of the original image.  
3. Alice generates a random sequence encrypts and share it with Bob.  
4. Alice sends the small pieces of the main images to Bob **OR**, randomize the pixel based on the generated sequence.
5. Using canvas and the secret sequence Bob stitches the pieces and see the images **OR**, receive the pixel randomized image and re-arranges the pixel based on random sequence (that's shared on 3rd step)

**Benefits**:  
1. This makes the image NON-Downloadable.  

The server has the small fragments of the images but not aware of the order and will not be able to stitch it to create the original image. And same goes for the "man in the middle"

(Limitation: doesn't work well for very small images and becomes slow for very large images)

---

Iteration 1: https://github.com/muke1908/chat-e2ee/projects/5