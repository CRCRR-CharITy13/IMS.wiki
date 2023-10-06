# Setting up workspace

1. Have Go, Yarn installed
2. Run “yarn install” in the gik-dashboard to generate node_modules
    - At this point you can run “yarn start” and the webpage will be generated
    - When I click login, I do not go to the login page but rather straight to the dashboard
        - However there is no information listed anywhere
3. Now we need to solve the problem of HOST and PORT not being set, we need to add that .env file
    - I’m using gik-ims.com for the COOKIE_DOMAIN for now, and it will be later updated in the /etc/hosts
    - Typing 127.0.0.1:3001 should give you a “404 page not found” response
    - If you want you can test it out additionally using HTTP requests
        - Let me know if you want more information on this
4. At this point the gik-dashboard is still not linked to the API so we still have the issue is the login still not doing anything but just sending us directly towards the dashboard. We fix this by adding the .env for the dashboard section
    - In the gik-dashboard folder we add the .env file with a single line: REACT_APP_API_URL = http://gik-ims.com:3001
    - I haven’t defined what gik-ims.com is, but if we run the gik-dashboard again, we get to the login
        - If we then click login we actually get to the login page
        - But there is no authentication happening, a sign that we are not linked
5. Final step is in the /etc/hosts file, we add: 127.0.0.1	gik-ims.com

With that final step it actually works, we can login and it gets authenticated