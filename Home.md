Welcome to the GD-HTML5 wiki!

## Methods
	/**
	 * GD Logger initializes the API.  You must do this first before anything else!
	 * @param	GameId			Your game id from GameDistribution
	 * @param	FGSId		Your game guid from GameDistribution
	 */		
	gd.logger.init(GameId:String, FGSId:String); 		

	/**
	 * GD Logger sends how many times 'PlayGame' is called. If you invoke 'PlayGame' many times, it increases 
	 * 'PlayGame' counter and sends this counter value. 
	 */		
	gd.logger.play();

	/**
	 * GD Logger sends how many times 'CustomLog' that is called related to given by _key name. If you invoke 
	 * 'CustomLog' many times, it increases 'CustomLog' counter and sends this counter value. 
	 * @param	key		Your custom key it should be maximum 10 chars
	 */		
	gd.logger.customlog(Key:String);

## Example

	/**
	 * Example
	 */
     <script src="http://api.submityourgame.com/main.min.js"></script>
     <script type="text/javascript">
        gd.static.useSsl = ('https:' == document.location.protocol);
        gd.logger.init("xxx", "xxx");
     </script>
