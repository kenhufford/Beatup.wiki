* Root
  * App
    * NavBar
    * Main Component
    * Footer

Main Components
* / 
  * Not signed in
    * SearchEvents
    * NearbyEventCarousel
    * CategoryEventCarousels
    * CategoriesIndex
  * Signed in
    * FindEvents
    * EventsByGroupIndex
    * EventsByCalendarIndex
  * /login
    * SessionForm
  * /signup
    * SessionForm
  * /groups/new
    * GroupForm
  * /groups/edit (should only be accessible if admin/founder)
    * GroupForm 
  * /groups/:groupId
    * GroupShow
      * GroupMainInfo
      * GroupNavBar
        * GroupAbout
        * GroupEvents
        * GroupMembers
        * GroupPhotos   
  * /event/new
    * EventForm
  * /event/edit (should only be accessible if admin/founder)
    * EventForm 
  * /event/:eventId
    * EventForm
      * EventMainInfo
      * EventDetails
      * EventAttendees
      * EventSideDetails
      * EventFooter
  * /users/:userId
    * Profile
    * GroupIndex