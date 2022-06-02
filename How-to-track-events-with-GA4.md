# Automatically tracked event

1. first_session
    1. 
2. session_start
    1. track by 30 mins
3. user_engagement
    - Has 2+page view events
    - OR has 1+ conversion events
    - OR that lasts 10+seconds
        - Can be customized-up to 60 seconds

# Enhanced measurement

admin⇒Data Streams⇒[select the website]

1. Page Views
2. Scrolls
    1. scrolled over 90%
3. Outbound clicks
4. Site search
5. Video engagement
6. File downloads

## Start the Develop mode for tracking

### Start the Preview monde on Tag Manager

![CleanShot 2022-06-02 at 09 13 04@2x](https://user-images.githubusercontent.com/70172849/171680954-5efc9367-adcb-4b9c-bd4e-03748a7466cf.png)

Once you click that the Tag Assistant opens up, and enter the URL

<img width="640" alt="CleanShot 2022-06-02 at 09 15 04@2x" src="https://user-images.githubusercontent.com/70172849/171681063-1bcfec78-a40b-4d8a-b5b1-3e24a36b54e6.png">


### Debug view on GA4 (Google Analytics 4)

Configure⇒DebugView

![CleanShot 2022-06-02 at 09 22 55@2x](https://user-images.githubusercontent.com/70172849/171681150-6f590bf3-52e8-432c-a4c8-3a6a8b332bbd.png)


## View the Event Data

1. Configure⇒Event
    
    Listed all the data that was send to the GA4
    
    ![CleanShot 2022-06-02 at 09 29 49@2x](https://user-images.githubusercontent.com/70172849/171681186-1055f265-ac53-48e7-aa8d-528df0e1fa1f.png)

2. Reports⇒Life cycle⇒Engagement⇒Events
        
    ![CleanShot 2022-06-02 at 09 31 45@2x](https://user-images.githubusercontent.com/70172849/171681315-9d988876-3d61-466d-b901-fb0135d75a8b.png)

    - Click the event name, you can get details of each events
3. Create own Report

Explore ⇒ Free Form

# Recommended Events

[Recommended events](https://support.google.com/analytics/answer/9267735?hl=en)

Those are GA4 recommended event names, try to use the same name if its listed

# **★**Custom Event

[Track custom events with Google Analytics 4 and Google Tag Manager (2022)](https://www.youtube.com/watch?v=SgZET3DZGEw)

## Create New Tag

[Create new Tags](https://www.notion.so/Create-new-Tags-eda2eaf05c1146d3a1904be39adf8d8d)

[Create New Tags on GTM](Create-New-Tags-on-GTM)
[Create New Tags on GTM](Create-New-Tags-on-GTM)

After the testing

on GA4 DebugView, we should see the new event

Example:

The menu_link_click event, I add “link_text” and “link_url” added as parameters

<img width="916" alt="CleanShot 2022-06-02 at 10 38 07@2x" src="https://user-images.githubusercontent.com/70172849/171682261-ab907311-daee-4e83-8d8b-9cc0d74ebbcf.png">


On GA4 DebugView

The menu_link_click showed up and on the Paramerts side, there are also customed parameter “link_text” that contant the Menu Text

![CleanShot 2022-06-02 at 10 37 10@2x](https://user-images.githubusercontent.com/70172849/171682330-5a1cce53-21e5-49cb-93f1-84a05eea4810.png)

## Register custom event

For the custom event, it still wont show up the GA4 until we defined

Go to :  Configure ⇒ Custom definitions,  and created custom demensions

![CleanShot 2022-06-02 at 10 47 26@2x](https://user-images.githubusercontent.com/70172849/171682525-3a61a6a9-43bc-409e-819e-f4bc53ec345d.png)

1. Demension name
    
    The name will show up on GT4
    
2. Select event parameter
    
    Since GA4 takes up to 24 hours to update the changes from GTM, the new parameter might not showing, we can wait or type the exact the same parameter name
    

## View the data

- Reports⇒Life cycle⇒Engagement⇒Events

# Create New Events (in the GA4 interface)

Go to : Configure ⇒ Events, and click Create event

Example of adding new events that track specific page

![CleanShot 2022-06-02 at 11 02 12@2x](https://user-images.githubusercontent.com/70172849/171682588-a3ad21c0-69fa-42e3-a41b-b09f673c94d0.png)

1. Custom event name
    - The name will showup on the GA4 report
2. For the conditions
    - Everytime **if** event_name equals page_view
    - **Where** page_location contains “/StoryReader”

# [Extra]Modify Event (in the GA4 interface)

when evet name not named parperly, and developer is not available

Go to : Configure ⇒ Events, and click Modify event

![CleanShot 2022-06-02 at 11 10 21@2x](https://user-images.githubusercontent.com/70172849/171682674-5e543d37-f085-4274-921d-f47f9cdb6409.png)

# Reference

[How to Track Events with Google Analytics 4 (Updated in 2022)](https://www.youtube.com/watch?v=RyoMaZ51agA)