# Embeds
Ah embeds, so many amazing options to choose from to spice up your messages. So, how do you possibly send it?(you are required to know what you are going to write). Please note:we wrote this expecting you to want an embed. An embed title is __not__ required if you do **not** want an embed.

***

## Worker Options
### **REQUIRED**-embed boolean
This is a boolean which for the worker comes from the url parameter ``em``, which accepts a boolean true or false value. When true, an embed will be included with the message. when false, there may not be any message sent(V1.0.0a/V1.0.0)
### Title(required)
A title is required for all embeds. If a title is missing, the embed(and message if in <v1.0.0) will **not** send. The worker url parameter is `emt` and accepts a string 
### Description(optional)
A description of the embed. Due to discord limitations, the limit is 2,000 characters. this is optional. To include a description, have the url parameter `emd` set to whatever description you want. emd accepts a string value
### embed color(optional)
Have a bar of a certain color on the side of your embed(this is how discord renders it). The url parameter used is `emc`, and accepts a string __hex__ value, including the #. THe worker will automatically format the color for discord and send the color in your embed.

***

## Interface Options
### Embed Details
 A place where all the options to create your embed are stored. This will hide embed creation options for that embed until you click on it. YOu can click on it again to hide it.
NOTE: >V1.0.0 you must click the embed dropdown for it to appear.(V1.0.0a-N/A)
### Embed Checkbox
This checkbox must be checked for an embed to be sent. It is the only checkbox.
### Title(required)
A title is required for all embeds. If a title is missing, the embed will **not** send. To create a title, put your title into the textbox to the right of the `Title:` text in the embed details tab (for each embed you want to send)
### Description(optional)
A description of the embed. Due to discord limitations, the limit is 2,000 characters. To create a description, put your description into the textbox to the right of the `Description(Optional):` text in the embed details tab (for each embed you want to send)
### Embed Color Selector
Have a bar of a certain color on the side of your embed(this is how discord renders it). Select your color and hit send.
| Version number  | Where to find it |
| ------------- | ------------- |
| v0.0.01  | N/A  |
| v0.0.02  | directly below the description input box  |
| v1.0.0a  | in each details dropdown area(labeled embeds 1-10)|
