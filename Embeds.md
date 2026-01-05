# Embeds
Ah embeds, so many amazing options to choose from to spice up your messages. So, how do you possibly send it?(you are required to know what you are going to write). Please note:we wrote this expecting you to want an embed. An embed title is __not__ required if you do **not** want an embed.

***

## Worker Options
### **REQUIRED**-embed boolean
This is a boolean which for the worker comes from the url parameter `em`, which accepts a boolean true or false value. When true, an embed will be included with the message. when false, there will be __no__ embed(but still may have a message)
### Title(required)
A title is required for all embeds. If a title is missing, the embed and message will **not** send. The worker url parameter is `emt` and accepts a string 
### Description(optional)
A description of the embed. Due to discord limitations, the limit is 2,000 characters. this is optional. To include a description, have the url parameter `emd` set to whatever description you want. emd accepts a string value
### embed color(optional)
Have a bar of a certain color on the side of your embed(this is how discord renders it). The url parameter used is `emc`, and accepts a string __hex__ value, including the #. THe worker will automatically format the color for discord and send the color in your embed.

***

## Interface Options
### Embed Details area
 A place where all the options to create your embed are stored. This will hide embed creatin options until you click on it. YOu can click on it again to hide it.
### Embed Checkbox
    THis checkbox must be checked for an embed to be sent. It is the checkbox next to the label `enable an embed for this message`(clicking on the label also works).
### Title(required)
    A title is required for all embeds. If a title is missing, the embed and message will **not** send. TO create a title, put your title into the textbox to the right of the `Title:` text in the Embeds Detail area.
### Description(optional)
    A description of the embed. Due to discord limitations, the limit is 2,000 characters. To create a description, put your description into the textbox to the right of the `Description(Optional):` text in the Embeds Detail area
### Embed Color Selector
Have a bar of a certain color on the side of your embed(this is how discord renders it). Select your color and hit send.
| Version number  | Where to find it |
| ------------- | ------------- |
| v0.0.01  | N/A  |
| v0.0.02  | directly below the description input box  |
