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
Popup('.popup', '.open-popup', 'close-popup')
```