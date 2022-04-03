HTML markdown
```html
<!-- Open popup button -->
<p class="open-popup">Open popup!</p>

<!-- Popup -->
<div class="popup">
  <div class="popup__wrapper">
    <div class="popup__content">
      <p class="popup__close close-popup">Close popup :(</p>
    </div>
  </div>
</div>
```

JavaScript
```javascript
Popup('.popup', '.open-popup', '.close-popup')
```

Clicking on .open-popup adds the class ._popup-opened to .popup, clicking on .close-popup removes this class.
You can hide or show .popup_wrapper by this class

For example: [https://codepen.io/fakeminer-the-selector/pen/popdYpv](https://codepen.io/fakeminer-the-selector/pen/popdYpv)