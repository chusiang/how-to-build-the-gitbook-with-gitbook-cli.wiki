Welcome to the how-to-build-the-gitbook-with-gitbook-cli wiki!

## book.json

- Disable the sharing link. (refs. the [gitbook\-plugin\-sharing](https://www.npmjs.com/package/gitbook-plugin-sharing))

  ```
  {
    "title": "BOOK_TITLE",
    "description": "BOOK_DESC", 
    "language": "zh-tw",
    "plugins": [
      "-sharing"
    ]
  }
  ```

