# Real Time Chat Application

[Video Demo](https://drive.google.com/file/d/1fDSSiK68vpGX7Ld6dHlOSbGuRj03MIGx/view?usp=sharing)

### How to run the chat application:
1) Run `node server.js` in terminal <br>
2) Visit `http://localhost:3000` <br>
3) Copy and paste the link from the browser and add a `?` at the end. <br>
`http://localhost:3000/?` <br>

(Make sure to click the link provided from running the first command)

### Lesson learnt:
Do not use Live Server to run client. There will be CORS issues -- Live server runs on port 5500 while my Socket.IO server is on port 3000. Since these are different ports, they count as different origins under browser security rules.