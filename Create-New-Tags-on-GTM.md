# Create new Tags On GTM (Google Tag Manager)

![CleanShot 2022-06-02 at 09 56 31@2x](https://user-images.githubusercontent.com/70172849/171683422-a96982cd-05bd-4d4b-9468-dc57a3f802fa.png)

![CleanShot 2022-06-02 at 09 58 19@2x](https://user-images.githubusercontent.com/70172849/171683468-3d08a308-0bf3-483d-94cb-6f2dbc9e5cb2.png)


# Tag Configuration

![CleanShot 2022-06-02 at 10 03 57@2x](https://user-images.githubusercontent.com/70172849/171683534-78bf5394-8c99-451a-a498-fdc82e69eaff.png)


1. Configuration Tag
    - Select “GA4 Config - G-2X …” that match with our GA4
2. Event Name
    - The name that GA4 will receive
3. Event Parameters
    - The name and value that is contained in Event
    - Value
        - if some values are not listed,
            - On Tag Manager: Valables ⇒ Configure, and add the missing variables
        - the value name you can find on Tag Assistant
                  
             ![CleanShot 2022-06-02 at 10 13 18@2x](https://user-images.githubusercontent.com/70172849/171683575-60a30f73-f476-44d8-92e0-85cc4e7a3838.png)
      

# Triggering

![CleanShot 2022-06-02 at 10 18 43@2x](https://user-images.githubusercontent.com/70172849/171683632-625d0f8d-aa77-4d36-bc2f-0187ac126f9c.png)

1. Trigger Type
    - Select suitable type, mostly we select under click
                
    <img width="867" alt="CleanShot 2022-06-02 at 10 21 06@2x" src="https://user-images.githubusercontent.com/70172849/171683797-54e217d4-3401-46c4-8733-ad89e58c06fa.png">



2. Some Clicks
3. Set up the specific filter to triggering the event
    - In this case, if the URL contains /StoryReader, it will trigger the event

## Save the new tage with name

For the event name, it will show up on Tag Assistant once the tag is triggered

# Preview

Click the Preview to test the new event

# Submit

Once finsihed, Submit the updates

Some time might take up to 24 hours to received by GA4