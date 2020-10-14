## Manage Jenkins

In this lab we will explore how we can update Jenkins settings to better utilize Jenkins:
- Your Jenkins setup should have your team name at top “Team XXXXXXXXX”.
- It should be capable to execute 5 tasks at a time
- You should be able to access Jenkins via a domain name i.e “<team>.salesforce.com:8080”
- Put a restriction in your Jenkins setup that a project can only be created with a convention that a team name should be prefixed (<team>.)
- Enable Maven & Java support in your Jenkins setup 

### Configuring the team name in Jenkins

- Go to Manage Jenkins > Manage Plugins and install the plugin called [Simple Theme](https://plugins.jenkins.io/simple-theme-plugin/).

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/simple-theme.png)

- Once the plugin is installed, go to the Manage Jenkins > Configure System > Themes and paste this CSS, and change "Tony Stark" with the theme name.

```css
.logo:after {
    content: 'Tony Stark';
    font-weight: bold;
    font-size: 40px;
    font-family:"Brush Script MT", cursive;
    margin-left: 200px;
    margin-right: 12px;
    color: Aqua;
    line-height: 40px;
}
```

![](https://github.com/Opstree-Learning/jenkins-lab/blob/master/screenshots/theme-css.png)

- Save and reload the page

