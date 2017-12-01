## Settings
The first thing you need to do in order to get your Game set up with this script is to include it in your source and supply a settings object. This object has 4 properties that are mandatory and they'll make a lot of sense when you see it :)

```javascript
let settings = {
    // This is the gameId you get when you've create a game on gamedistribution.com
    gameId: "4f3d7d38d24b740c95da2b03dc3a2333",    

    // Along with the gameid you'll also be supplied a userId, put it here
    userId: "31D29405-8D37-4270-BF7C-8D99CCF0177F-s1",

    // This function will be called when the ad begins and when your game should be paused. It's required that you mute your game at this point
    pauseGame: function () {
        game.pause(); //example
    },

    // This callback is called when the ad is finished, you can resume your game and unmute your audio
    resumeGame: function () {
        game.resume(): //example
    },

    // Called when the gdApi initlialized, will be deprecated soon
    onInit: function (data) {
        console.log("Init: ", data);
    },

    // Called when an error appears in the gdApi, will be deprecated soon
    onError: function (data) {
        console.log("Error: ", data);
    }
};
```

## Include script
After settings up your settings object (with the correct game- and user-id) you can now include the script with the following piece of code:
```javascript
//Include the gdApi script
(function(i,s,o,g,r,a,m){
    i['GameDistribution']=r;i[r]=i[r]||function(){(i[r].q=i[r].q||[]).push(arguments)};i[r].l=1*new Date();a=s.createElement(o);m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a, m);
})(window, document, 'script', '//html5.api.gamedistribution.com/libs/gd/api.js', 'gdApi');


//Initialize the gdApi script with the previously defined settings
gdApi(settings);
```

## Show banner ad
Now everything should be set up for you. All you need to do now in order monetize yuor game is to call showBanner() at the appropriate time in your game. This showBanner() call should be behind a touchUp/mouseUp event in order to work correctly on mobile and adhere by the ad rules.

```javascript
nextButton.addEventListener('mouseUp', function () {
    gdApi.showBanner();
});
```

### Upload the game
When uploading the game it will be mentioned that you need to zip the root of your folder. This can be an issue on iOS. This will be fixed at some point, until then - if you can't manage, please try to zip your game using Windows or Linux.

## Activate the API
You will need to activate and verify the API integration, after API integration and uploading your game. Browse to your game its edit page within the control panel on Gamedistribution.com (<a href="https://gamedistribution.com/ControlPanel" target="_blank">https://gamedistribution.com/controlpanel</a>). Make sure you have uploaded your game. While on this edit page you must view your new in-game preroll advertisement once, in order to activate and verify. Your game will then be flagged to have a valid integration of the API and your game can be requested for publishing. Please contact <a href="mailto:support@gamedistribution.com" target="_blank">support</a> if you're having any trouble concerning this step.

