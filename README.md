Documentation 


Files

index.html – main file with the page structure. It also links to the CSS for styling and has the JavaScript code for the carousel.

index.css – styles for the carousel (layout, responsive design, etc.).

JavaScript inside index.html – handles loading reviews, showing them, and the next/previous navigation.


How it works

The page has some sample reviews (hardcoded for now).

The carousel shows a few reviews at a time.

On desktop it shows 4 reviews.

On mobile it shows 2 reviews.

You can click Next and Previous buttons to move through the list.

When the window is resized, it updates how many reviews are visible and resets back to the start.


Functions / Logic

fetchReviews() – right now it just returns mock data. Later, you can connect it to the Google Places API using a real API key.

showReviews() – clears the carousel and fills it with the right number of reviews starting from the current index.

prevBtn / nextBtn – update the index when buttons are clicked and then call showReviews() again.

resize event – changes the number of visible reviews if the screen size changes.

Google Places API (future work)

Replace the mock data with a real API request.

You’ll need a Google Places API key and a place_id.

API endpoint looks like this:

//  =>   https://maps.googleapis.com/maps/api/place/details/json?place_id=YOUR_PLACE_ID&fields=reviews&key=YOUR_API_KEY

online preview link  below on netlify 

https://legendary-syrniki-4a6947.netlify.app/


Styling

Flexbox is used to arrange the review boxes.

Media queries handle the 2-on-mobile vs 4-on-desktop layout.

Buttons are styled to look simple and are disabled when you reach the start or end of the list.
