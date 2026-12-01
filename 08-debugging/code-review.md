## Code Review Exercise

Write your code review here in markdown format.

# Code Review

## Issue #1: Submit and Reset Buttons Outside the Form

**File:** `index.html` (lines 484–490)

**Issue and explanation:**

The Submit and Reset buttons are placed outside the `<form>` element. This is a problem because the buttons are not automatically associated with the form, meaning clicking them will not submit or reset the form as intended.

To fix this issue, the buttons should be moved inside the `<form>` element so they can function correctly.

**Initial code:**

```html
</form>
<div
  class="form space-evenly-distributed-row-container form-buttons-container"
>
  <input class="form-button" type="submit" value="submit" />
  <input class="form-button" type="reset" value="reset" />
</div>
```

**Updated code:**

```html
<div
  class="form space-evenly-distributed-row-container form-buttons-container"
>
  <input class="form-button" type="submit" value="submit" />
  <input class="form-button" type="reset" value="reset" />
</div>
</form>
```

This ensures both buttons are associated with the form and can perform their intended actions.

---

## Issue #2: Loading Indicator Breaks When Reloading Cat Facts

**File:** `index.js` (lines 18–26 and 44–47)

**Issue and explanation:**

The website uses a loading indicator while fetching cat facts from an API. However, after the first request finishes, the code replaces the loading container's entire class attribute with `display-none`.

This removes the original `loading-container` class. When the user clicks the reload button, the `createLoadingContainer()` function can no longer find the element using `document.querySelector('.loading-container')`. As a result, attempting to append the loading image causes an error, preventing the new request from running.

To fix this, we can use `classList.add()` and `classList.remove()` instead of replacing the entire class attribute. This allows us to hide and show the loading indicator without removing its original class.

**Initial code:**

```javascript
const createLoadingContainer = function () {
  const loadingContainer = document.querySelector('.loading-container');
  const loader = document.createElement('img');
  loader.src = '../../images/loader.gif';
  loader.alt = 'loader gif while the data loads';
  loader.width = 60;
  loader.height = 60;
  loadingContainer.append(loader);
};

// Inside fetchCatFacts()
createLoadingContainer();

// Inside finally
const loading = document.querySelector('.loading-container');
loading.setAttribute('class', 'display-none');
```

**Updated code:**

```javascript
const createLoadingContainer = function () {
  const loadingContainer = document.querySelector('.loading-container');

  loadingContainer.classList.remove('display-none');
  loadingContainer.replaceChildren();

  const loader = document.createElement('img');
  loader.src = '../../images/loader.gif';
  loader.alt = 'loader gif while the data loads';
  loader.width = 60;
  loader.height = 60;

  loadingContainer.append(loader);
};

// Inside fetchCatFacts()
createLoadingContainer();

// Inside finally
const loading = document.querySelector('.loading-container');
loading.classList.add('display-none');
```

This preserves the original CSS class while allowing the loading indicator to appear and disappear correctly. Using `replaceChildren()` also prevents multiple loading images from accumulating when the user reloads the cat facts.