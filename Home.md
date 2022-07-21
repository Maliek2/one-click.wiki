Welcome to the one-click wiki!

As far I can see display:none method for not showing AdSense ad, does work with (asynchronous) link units and I think it does work for all asynchronous AdSense units. (For every AdSense snippet with adsbygoogle.js in script src.)

But, you are right: AdSense Help Center is not mentioning "asynchronous" and it explicitly says "Hiding ad units at anytime (e.g., display:none), unless you're implementing a responsive ad unit".

My wild guess is that might be because there are already @media queries in original responsive code (code you get from the AdSense dashboard), and the risk of error and the number of modifications are minimal:

removing inline style attribute from ins tag
updating "default" class declaration block in style tag ("first line")
applying display:none on ins tag via custom class (.adlinkunit1 in example below)
So this should work for you ("link ads are shown only on larger screens (say for min-width:800)":

![FB_IMG_7760917217671752346](https://user-images.githubusercontent.com/104944194/180246037-77fe6be4-7db5-40c1-85b4-1fc164d20c9f.jpg)
