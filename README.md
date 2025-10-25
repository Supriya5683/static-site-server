
# My Static Website 🌐

This is a simple static website deployed using **Nginx** and **GitHub Actions / rsync**.

---

## 🚀 Deployment Instructions

### 1. Build / Update Your Site
Make sure your website files (like `index.html`, `style.css`, etc.) are inside the `my-static-site/` folder.

### 2. Deploy to Server
Run the following command from your local machine to deploy changes:

```bash
rsync -avz my-static-site/ root@206.189.141.212:/var/www/my-static-site/
````

This will copy all updated files to your web server.

---

## 🖥️ Server Configuration

* **Server:** Ubuntu (DigitalOcean)
* **Web Server:** Nginx
* **Path:** `/var/www/my-static-site/`

Nginx configuration example:

```nginx
server {
    listen 80;
    server_name 206.189.141.212;

    root /var/www/my-static-site;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

---

## 🔗 View the Site

After deployment, open your browser and go to:

👉 [http://206.189.141.212](http://206.189.141.212)



Would you like me to include GitHub Actions workflow steps inside the README too (so it auto-deploys when you push `index.html` changes)?
```
