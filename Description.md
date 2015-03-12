# Introduction to the client side search problem

We are often faced with supporting a search bar in our web applications where the searchable content is more or less the content that is displayed on screen. Since the content may be large, such a search facility is handy.

I had this requirement when I was trying to build a search bar for a language's specification. Usually when I go to a specification like http://es5.github.io/ , the biggest problem is that I can't search content easily. For instance if I have to search for 'ToBoolean', then I will hit Ctrl-F and search like I search any site. Clearly this is not the best way possible, as it will show all matches and shows them in the order of their occurrence in the document. In a document like the ECMAScript specification with so many cross links, the first match is often not the one we desire.

So, to solve this problem, I wanted to build a search bar like Google. It had to be very simple and easy to use.

**Features:**

1. Results are arranged in terms of importance
2. At one point you can see only one result
3. To see the previous/next result, use Ctrl and (left key/right key)
4. The current result is shown by highlighting in that light blue color you see in wikipedia link entries.

Ok, now the biggest challenge I had was building the first feature.

In my search I came across [lunr](http://lunrjs.com/), a simple light-weight search engine using javascript. You need to give it data and it will index it and score the results for you. This is how it works:
1.) First you tell lunr, what fields you want to consider for searching.
2.) Then you can optionally tell lunr, the weight each field has in terms of search result relevance. A simple boosting idea would be to give headings a boost.
3.) Now, you will have to add data that needs to be searched. This can be done in two ways:
     i.) By downloading your HTML file and parsing it using a library like html2json.js and htmlparser.js
    ii.) By parsing your HTML tags inside of your HTML page by using jQuery/simple DOM methods like document.getElementsByTagNames
4.) lunr creates indexes and sends it through a pipeline which creates nodes on a tree for efficient storage of words.
5.) Now that you have added data to be searched, start searching! Each search returns an array of results sorted in order of relevance.

I have implemented this simple search for the specification and it worked like magic. The problem I was having was that my HTML file was too large, so building indexes at runtime would be time consuming. So I figured either index building should happen in the background or the index should be sent to the end user in a js file. 

So, I created the index and picked the index object created and pasted it to another file. Then I shipped this new file and it works the same. The problem is this file is huge ~188 kB. All this just to index headings(h1,h2,h3,h4,h5,h6). I haven't even searched paragraphs.

So, if your site is small, you don't have to worry about this, but if it is huge, then take a moment to see if you are okay with the index file size that needs to be shipped. You could alternatively set up a server end point that could return results, but for my case that would be overkill. I figured my js file would be cached anyway!

Then again, remember that we have to keep the number of js files to a minimum, as even though the js files would be cached, each time the url is requested, the browser needs to check if the js file changed since the last visit. This is a slightly time consuming affair. So keep the number of js files to a minimum.