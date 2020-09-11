Below is an example of current recommended best practices for using Node Agent SDK to connect and stay connected to Live Person Messaging Service.

It is important to note that when the Agent object is instantiated it will immediately execute a multi-step connection process, this includes several http requests to generate an authentication token, the SDK then attempts to establish a websocket connection to the messaging service. The example below shows our current recommended best practices for handling any errors that occur during this process.

There are certain situations where generating an authentication token is not necessary and could potentially cause undue burden on liveperson. The code below shows how to avoid these unnecessary calls.

Please note, this example only addresses connection concerns, please see other examples for information on sending messages, routing conversations, etc.

```javascript
const Agent = require('./../../lib/AgentSDK');

class StayConnectedAgent extends Agent {
    constructor(conf) {
        super(conf);

        this.conf = conf;

        this.on('connected', this.onConnected.bind(this));

        /**
         * Error events come from many sources
         * In this example, we are handling errors related to HTTP REST APIs
         */
        this.on('error', (err) => {
            // NodeAgentSDK is designed to keep your bearer token valid for as long as the lifetime of the application
            // If you encounter a 401, please check your credentials and configurations
            if (err && err.code === 401) {
                return;
            }

            // Errors with error codes less than 1000 are HTTP errors
            // When HTTP errors are encountered in this case, we should try to reconnect with a token generation
            if (err && err.code < 1000) {
                this.reconnectWithDelay(false);
            }
        });

        /**
         * Closed events are associated with WS connections to the Messaging Service
         * The parameter of the event is the close code for the WS connections
         */
        this.on('closed', (code) => {
            // Stop the keep alive
            if (this._pingClock) clearInterval(this._pingClock);
            
            // reconnect, control reauthentication based on error code
            switch (code) {
                // Authentication issue
                case 4401:
                case 4407:
                case 1011:
                    this.reconnectWithDelay(false); // regenerate token
                    break;
                // Non-authentication issue
                default:
                    this.reconnectWithDelay(true); // do not regenerate token
                    break;
            }
        });
    }

    reconnectWithDelay(skipTokenGeneration = false) {
        // attempt reconnect after 10 seconds
        setTimeout(() => {
            this.reconnect(skipTokenGeneration);
        }, 10000);
    }

    onConnected() {
        // TODO Make subscriptions, set online, etc
        // Refer to examples/MyCoolAgent.js for more information

        // Start the keep alive process
        // all connections to messaging service need to have at least one active request per minute
        // getClock is a quick no-op to achieve this
        this._pingClock = setInterval(this.getClock, 30000);
    }

}
```