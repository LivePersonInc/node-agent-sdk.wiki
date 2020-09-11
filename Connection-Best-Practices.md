```
const Agent = require('./../../lib/AgentSDK');


class StayConnectedAgent extends Agent {
    constructor(conf) {
        super(conf);

        this.conf = conf;

        this.on('connected', this.onConnected.bind(this));

        this.on('error', (err, context) => {
            // 401
            // Please check your credentials
            if (err && err.code === 401) {
                return;
            }

            // HTTP Error
            if (err && err.code < 1000) {
                this.reconnectWithDelay();
            }
        });
        
        this.on('closed', (code) => {
            if (this._pingClock) clearInterval(this._pingClock);
            switch (data) {
                // Authentication issue
                case 4401:
                case 4407:
                case 1011:
                    this.reconnectWithDelay(); // regenerate token
                    break;
                // Non-authentication issue
                default:
                    this.reconnectWithDelay(true); // do not regenerate token
                    break;
            }
        });
    }

    reconnectWithDelay(skipTokenGeneration = false) {
        setTimeout(() => {
            this.reconnect(skipTokenGeneration);
        }, 10000);
    }

    onConnected() {
        // Make subscriptions, set online, etc

        // start the keep alive process
        this._pingClock = setInterval(this.getClock, 30000);
    }

}

module.exports = StayConnectedAgent;
```