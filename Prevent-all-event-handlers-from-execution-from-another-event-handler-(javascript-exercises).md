Prevent all event handlers from execution from another event handler
------

[Problem?](#)

I have a problem which is shown in here https://jsfiddle.net/1r3duo6L/

There is a `button` and a `p` elements wrapped inside a div. Assume that I have referenced two js files in this page. One is written by me and the other I got from a third party vendor(plugin/library).
I am trying to show a text when user clicks the button. Unfortunately, only now I came to know that some code from the third party js also has an event for this button, which shows some other text. So what happened now is that whenever the user click the button, he is able to see only the text set by the plugin. Since it is a plugin, you cannot go in there and do anything. Help me out from this

_HTML_
```html
<div style="" class="main-container">

  <button id='clickbtn' class='btn'>Click Me</button>
  <p id='label'></p>

</div>
```
_Javascript_
```javascript
//Your event
document.getElementById('clickbtn').addEventListener('click', function() {

  document.getElementById('label').innerText = 'Text from me';
});


//You cannot do anything over here

document.getElementById('clickbtn').addEventListener('click', function(e) {

  document.getElementById('label').innerText = 'Text from unruly developer';
});
```

[Solutions](#)

This situation can be happened when we aggressively depends on plugins/libraries. There are chances where codes written in the plugins can play with developer created events. In javascript, the order of execution is important. If there are multiple event handlers registered for a single DOM element, the order of event handlers fired will be in the same order in which the event handlers are registered. If we take the above case, the event written by developer is registered first followed by the event written by the plugin. So the `p` will be set as 'Text from me'(from developer event) and immediately it will be replaced by _'Text from unruly developer'_(from plugin event). This is the reason why the user is  not able to see _'Text from me'_.

The first thing many would think to do is to change the order of events. No you can't. At least not in every situations. Because this plugin might have a dependency to some other plugins(say jquery) and changing the order may cause issue in functionalities. The most reasonable thing to do is to prevent all the events from firing regardless of where it comes.

**1. *Using stopImmediatePropagation() method (vanilla js)***

```javascript
document.getElementById('clickbtn').addEventListener('click', function(e) {
  e.stopImmediatePropagation();
  document.getElementById('label').innerText = 'Text from me';
});
```
**2. *Using stopImmediatePropagation() method (jquery)***

```javascript
$('#clickbtn').click(function(e)
{
     e.stopImmediatePropagation();
     $('#label').text('Text from me')
})
```

What we did is that we stopped all events which are waiting ready to fire after the current event. So every click event which are registered to the button will not be fired anymore. Please note that `stopImmediatePropagation()` cannot stop any events which are registered before the current event. But in this case this will work perfectly fine

Note:- As a solution to this problem, some try to remove the event handlers from button's click once after the current event is fired. But the problem is, this will remove all the events including the current one, i.e: button click will work only once

[Conclusion](#)

`stopImmediatePropagation` is used inside an even handler method which prevents all event handlers from execution other than the method which it is residing



