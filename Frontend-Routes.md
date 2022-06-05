## `/` Landing Page (splash)
* Navigation Bar
* Sign-Up button
* Log-In button
* Footer
### API Routes 
* **GET** `/api/photos`
* **GET** `/api/albums`
* **GET** `/signup` 
* **GET** `/login`

##  `/photos` Photo Gallery Page  

* Navigation Bar 
* Add photo button
    * **POST** `/api/photos`
* Photos
    * **GET** `/api/photos`
* Comment 
    * **POST** `/api/comment`

## `/photo/new` Photo creation Page 

* Navigation 
* Form (modal) 

## `/photo/:photoId` Photo Detail Page 

* Navigation Page 
* Photo - edit/delete photo by owner
    * **GET** `/api/photos/:photoId` Get a specific photo 
    * **PUT** `/api/photo/:photoId` Update a photo 
    * **DELETE** `/api/photo/:photoId` Delete a photo
* Comments 
    * **GET** `/api/comments` Get all comments
    * **PUT** `/api/comments/:commentId` Edit comment 


 

