# Welcome to the CSS # Tricks & Tips!
## Display divs in a grid format with responsive easily with below CSS script
![image](https://github.com/PrasanthReddy-Chittapu6683/CSS-Tricks/blob/main/images/DivsGridFormat1.PNG)

* Gaps between each div in Row and Column wise
````
    row-gap: 20px;
    column-gap: 20px;
````
 
## HTML & CSS Code snippet:
````
<!DOCTYPE html>
<html lang="en">
  <head>
    <style>
      .link-list {
        row-gap: 20px;
        column-gap: 20px;
        grid-template-columns: 1fr 1fr;
        display: grid;
        font-family: "Nunito Sans", -apple-system, ".SFNSText-Regular",
          "San Francisco", BlinkMacSystemFont, "Segoe UI", "Helvetica Neue",
          Helvetica, Arial, sans-serif;
      }
      .link-item img {
        height: 40px;
        width: 40px;
        margin-right: 15px;
        flex: none;
      }
      .link-item {
        display: block;
        padding: 20px 30px 20px 15px;
        border: 1px solid #00000010;
        border-radius: 5px;
        transition: background 150ms ease-out, border 150ms ease-out,
          transform 150ms ease-out;
        color: #333333;
        display: flex;
        align-items: flex-start;
        text-decoration: none;
      }

      .link-item span {
        font-size: 14px;
        line-height: 20px;
      }

      .link-item strong {
        font-weight: 700;
        display: block;
        margin-bottom: 2px;
      }
      .link-item span {
        font-size: 14px;
        line-height: 20px;
      }
    </style>
  </head>
  <body>
    <div class="link-list">
      <a href="#" target="_blank" class="-a link-item">
        <img src="stories/assets/plugin.svg" alt="plugin" class="  " />
        <span class="-span css-2ltd27">
          <strong>Heading 1</strong> Description ........ As you go.
        </span>
      </a>
      <a href="#" target="_blank" class="link-item">
        <img src="stories/assets/plugin.svg" alt="Build" class="" />
        <span class="">
          <strong>Heading 2</strong> Description ........ As you go.
        </span>
      </a>
      <a href="#" target="_blank" class="link-item">
        <img src="stories/assets/plugin.svg" alt="colors" class="  " />
        <span class="">
          <strong>Heading 3</strong> Description ........ As you go.
        </span>
      </a>
      <a href="#" target="_blank" class="link-item">
        <img src="stories/assets/plugin.svg" alt="flow" class=" " />
        <span class="">
          <strong>Heading 4</strong> Description ........ As you go.
        </span>
      </a>
    </div>
  </body>
</html>
````