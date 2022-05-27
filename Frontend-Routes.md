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

##  `/api/photos` Photo Gallery Page  

* Navigation Bar 
* Add photo button
    * **POST** `/api/photos`
* Photos
    * **GET** `/api/photos`
* Comment 
    * **POST** `/api/comment`

## **POST** `/api/photo/new` Photo creation Page 

* Navigation 
* Form (modal) 

## `/api/photo/:photoId` Photo Detail Page 

* Navigation Page 
* Photo - edit/delete photo by owner
    * **GET** `/api/photos/:photoId` Get a specific photo 
    * **PUT** `/api/photo/:photoId` Update a photo 
    * **DELETE** `/api/photo/:photoId` Delete a photo
* Comments 
    * **GET** `/api/comments` Get all comments
    * **PUT** `/api/comments/:commentId` Edit comment 


## `/api/album` Albums Page 

* Navigation Bar 
* Albums 
    * **GET** `/api/albums` Gets all albums
    * **POST** `/api/albums` Create a new album
    * **PUT** `/api/album/:albumId` Update an album 
    * **DELETE** `/api/album/:albumId` Delete an album
    * **GET** `/api/photos/:albumId` Get a specific album 

## `/api/album/:albumId` Specific Album Page 

* Navigation Bar 
* Image display buttons (bonus)
* Photo from album 
   * **GET** `/api/photos/:photoId` Get a specific photo 
   * **DELETE** `/api/album/:albumId/:photoId` Delete a photo from specific album 
   * **PUT** `/api/album/:albumId` Update an album
 

