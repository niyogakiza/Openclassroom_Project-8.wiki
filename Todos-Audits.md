### Todos Audits
Todos Audits seems better than the TodoListMe, The 
**Performance  92, 
Accessibility 94, 
Best Practice 75** 
but **Progressive web App is low to 27**
Here is what I see that can be improved:

* Add a viewport meta tag to optimize your app for mobile screens.
* If the width of your app content doesn't match the width of the viewport, your app might not be optimised for mobile screens.
* Link elements are blocking the first paint on your page. Consider inlining critical links and deferring non-critical ones
* Enable text compression, text-based responses should be served with compression(gzip or deflate) to minimize total network bytes.
* Programmatically associate labels to all form controls and ensure there are non-duplicate labels.you can do this by using an imlicit<label>, explicit <label>, aria-label or aria-labelledby.
* Ensure all text elements have sufficient color contrast between the text in the foreground and background color behind it.


