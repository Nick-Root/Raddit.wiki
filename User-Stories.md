# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm in the `signup modal` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm in the `login modal` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button in both the `signup` and `login` modals to allow me to visit the site as a guest without signing up or logging in.
  * When I'm in either the `signup` or `login` modals:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the home page.
      * So that I can easily log out to keep my information secure.


## Communities

### Create Community

* As a logged in user, I want to be able to create a new Community. 
   * When I'm on the home (`/`) page:
      * I can click on the create community button on the navbar.
      * So that I can post my community on the forum for other users to respond to.

### Viewing Communities

* As a logged in _or_ logged out user, I want to be able to view a selection of the most popular communities.
   * When I'm on the home(`/`) page:
     * I can view communities posted in the order of most popular first, displaying the most popular post in the community.
      * So that I can read the recent communities that may interest me.

* As a logged in _or_ logged out user, I want to be able to view a specific community.
   * When I'm on the `/community/:communityname` page:
      * I can view the content of the community.

* As a logged in user I want to be able to see a list of all of the communities I have created.
   * When I am on the `/community/current` page:
     * I can view all of the communities that I have created.

### Updating Communities

* As a logged in user, I want to be able to edit my communities by clicking an Edit button associated with the community anywhere that the community appears.
  * When I'm on the `/`, `/community/:communityname`, or `/community/current` pages:
    * I can click "Edit" to make permanent changes to communities I have created.
      * So that I can fix any errors or reword any of my communities. 

### Deleting Communities

* As a logged in user, I want to be able to delete my communities by clicking a Delete button associated with the community anywhere that community appears.
  * When I'm on the `/`, `/community/:communityname`, or `/community/current` pages:
    * I can click "Delete" to permanently delete a community I have created.
      * So that if I don’t like the community I created, I can easily remove it.


## Posts

### Create Posts

* As a logged in user, I want to be able to create new posts.
  * When I'm on the `/community/:communityname` page:
    * I can click on the create a post button and make a post related to the community
      * So that I can further the discussion in a community

### Viewing Posts

* As a logged in _or_ logged out user, I want to be able to view a list of the posts
  * When I'm on the `/community/:communityname` page:
    * I can view the most recent posts in that community.
      * So that I can read and interact with the most recent posts.

 * When I’m on `/posts/current`:
    * I should see a list of questions that I have made


### Updating Posts

* As a logged in user, I want to be able to edit my posts by clicking on a pop up with the edit option.

  * When I'm on the `community/:communityname` and `/community/:communityname/:postId` pages:
    * If I’m a logged in user, I should click on an edit button to edit a post I’ve made. 
      * So that I can edit my post if I need to.
 
  * When I’m on `/posts/current`:
    * I should see a list of posts that I have made with a button to edit post.
      * So that I can edit all my posts in one place

### Deleting Posts

* As a logged in user, I want to be able to delete my post by clicking a delete option that pops up with a modal to confirm deletion.

   * When I'm on the `community/:communityname` and  `community/:communityname/:postId` pages:
     * If I’m a logged in user, I should click on a popup option to delete the posts I’ve made. 
       * So that I can delete my posts if I need to.
  
  * When I’m on `/posts/current`:
    * I should see a list of posts that I have made with a popup option to delete my post.
      * So that I can delete all my posts in one place
