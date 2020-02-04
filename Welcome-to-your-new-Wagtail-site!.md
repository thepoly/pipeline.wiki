When you visit your localhost and this message is displayed on a white screen, you're ready to start setting up the articles and pages within Pipeline.

### Admin panel
You can get to the admin panel via localhost:8000/admin. The login credentials should be the same for the superuser you made on your Postgres database. 

### Setting up a homepage
1. Navigate to localhost:8000/admin/pages and delete the page there.
2. First, you have to create an article page that can go on your homepage. Click "add child page" and publish an article page.
3. Click "add child page," and create a home page. Call it "Home" and feature the article that you made on the page.
4. Publish the page. 
5. Navigate to Settings > Sites. Click the "Add a site" in the top right corner. The hostname and port are whatever you set them to be (typically localhost and 80 respectively), and the root page should be the home page you just made.

### Creating something similar to [poly.rpi.edu](poly.rpi.edu)
1.
