Welcome to the IReadIt wiki!

# Overview: major components

## A web service to automatically run [Tesseract](https://github.com/tesseract-ocr/tesseract) on a URL.

Implementations already exist:

1. [tesseract-web-service](https://github.com/guitarmind/tesseract-web-service)
2. [tesseract-web](https://github.com/jaytaylor/tesseract-web) - this one works sustantially better, in my experience.

Both require Twitter image URLs to be URL-encoded, probably because Twitter uses query parts within image URLs.

## A cache, to prevent overloading the Tesseract web service

OCR is quite processor heavy; repeatedly scanning the same image is something we can't afford to do. So there's two levels of caching required:

1. **Basic HTTP caching**. This can be done by [Squid](http://www.squid-cache.org/) or similar, but will only work if the images submitted share the same URL;
2. **Image hash caching**. This is more specialised: the image would be uploaded and an MD5 sum or similar hash taken of the contents; this would be compared against a database of previously scanned images, and, if matched, the text for the match returned.

Note that neither of these approaches will protect against hostile actors deliberately trying to overload the system; now will they protect against lazy actors posting a whole bunch of images of text and expecting the bot to sort them all out.

## A Twitter bot to which users can subscribe

Once a user has authorised the bot, it will watch their Twitter posts for posts containing images; if an image is seen, automatically submit it to the Tesseract service; if the service responds with text, automatically posts a response to their post with a post or sequence of posts containing the text seen.

## A Twitter bot which users can invoke

This bot would operate like `@ThreadReaderApp`; any user, whether subscribed or not, could respond to a post containing an image with a tweet like

    @IReadIt, please read it for me!

and the bot would respond either with the text read from the image, or an apology if it could not find text in the image.

# Limitations

This system would be vulnerable to overload, either as a result of hostile action or as a result of excessive popularity; it would be quite compute heavy, and if it became widely popular would be expensive to run. Consequently it would have to be subsidised, ideally by the social media providers themselves but otherwise by organisations like RNIB or the state.

Optical character recognition is not perfect; it won't be able to read handwriting, or text on complicated backgrounds, or very distorted texts. It will also need some hint as to the source language, although those can probably in most cases be taken from the language preferences of the user who posted the tweet. The service could not guarantee to correctly transcribe tweets, but only to use best efforts.

It's possible that people will post deliberately obscene or libellous messages in images and there might be legal implications for transcribing those - that's a bit outside my sphere of expertise.