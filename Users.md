Endpoints: 

1) Create a user
   # POST /users
   # POST /users.json

URL: /users.json?user[email]=xyz.com&user[password]=testing

Errors: 

- 500: user could not be saved
- 400: error during saving of the user

Dummy JSON:

{
  "id": 7,
  "email": "r@r.com",
  "name": null,
  "phone_number": null,
  "description": null,
  "zip_code": null,
  "created_at": "2015-11-03T20:59:27.657Z",
  "updated_at": "2015-11-03T20:59:27.657Z",
  "profile_pic_file_name": null,
  "profile_pic_content_type": null,
  "profile_pic_file_size": null,
  "profile_pic_updated_at": null,
  "password_digest": "$2a$10$hLvFpih3xNoJaH5Yo3Dx8.HJN266NM06akeCfXl7592vKJ7S2jrM2"
}

2) Update a user
  # PATCH/PUT /users/1
  # PATCH/PUT /users/1.json
  
URL: /users/1.json?user[name]=Eric&user[description]="I am a happy farmer."

Errors: 
- 404: user could not be found with this id

Dummy JSON: 

{
  "id": 7,
  "email": "r@r.com",
  "name": "Ruti",
  "phone_number": null,
  "description": null,
  "zip_code": 27701,
  "created_at": "2015-11-03T20:59:27.657Z",
  "updated_at": "2015-11-03T21:00:27.754Z",
  "profile_pic_file_name": null,
  "profile_pic_content_type": null,
  "profile_pic_file_size": null,
  "profile_pic_updated_at": null,
  "password_digest": "$2a$10$hLvFpih3xNoJaH5Yo3Dx8.HJN266NM06akeCfXl7592vKJ7S2jrM2"
}

3) Show a user, also includes all crop information
  # GET /users/1
  # GET /users/1.json

Dummy JSON: 

{
  "id": 7,
  "email": "r@r.com",
  "name": "Ruti",
  "phone_number": null,
  "description": null,
  "zip_code": 27701,
  "created_at": "2015-11-03T20:59:27.657Z",
  "updated_at": "2015-11-03T21:00:27.754Z",
  "number_of_crops": 1,
  "crops": [
    {
      "id": 3,
      "crop_type_id": 3,
      "user_id": 7,
      "description": "This beet is delectable. You want to trade me for this beet.",
      "weight": 4
    }
  ]
}



4) Delete a user
  # DELETE /users/1
  # DELETE /users/1.json

