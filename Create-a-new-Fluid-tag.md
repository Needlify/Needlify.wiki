## Add the tag

Start by updating the file `src/Service/Parsedown/FluidTagParsedown.php`.

## Security header

If the tag needs to make request, load somethings from outside the website, don't forget to update the `Content-Security-Policy` header.