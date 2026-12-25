# Send a first request

Each example sends one real SMS that the account is billed for, so confirm with the user before running one. It prints the result or the error. The examples read the API key, the sender, and the recipient from environment variables, so they run as pasted:

```bash
export WAVIX_API_KEY="your_api_key"
export WAVIX_FROM="your Sender ID or number"
export WAVIX_TO="+14155550100"
```

In the sandbox, `WAVIX_TO` must be the number verified at sign-up. A `2xx` result means Wavix accepted the message; its delivery status arrives later in a delivery report (see wavix-webhooks). The SDK examples turn off the SDK's own retries, so a failed send is never repeated before the code checks whether it went out (wavix-api-integration).

## cURL

```bash
curl -X POST "https://api.wavix.com/v3/messages" \
  -H "Authorization: Bearer $WAVIX_API_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"from\": \"$WAVIX_FROM\", \"to\": \"$WAVIX_TO\", \"message_body\": {\"text\": \"Hello from Wavix\"}}"
```

## Node.js

Add the [`wavix-node-sdk`](https://github.com/Wavix/wavix-node-sdk#installation) package to the project, save the code as `send-sms.mjs`, and run `node send-sms.mjs`.

```javascript
import { WavixClient, WavixError } from "wavix-node-sdk";

const client = new WavixClient({ token: process.env.WAVIX_API_KEY });

try {
  const message = await client.smsAndMms.messages.send({
    from: process.env.WAVIX_FROM,
    to: process.env.WAVIX_TO,
    message_body: { text: "Hello from Wavix" },
  }, { maxRetries: 0 });
  console.log(message);
} catch (err) {
  if (!(err instanceof WavixError)) throw err;
  console.error(err.statusCode ?? "no status", err.message, err.body ?? "");
}
```

## Python

Add the [`wavix-python-sdk`](https://github.com/Wavix/wavix-python-sdk#installation) package to the project, save the code as `send_sms.py`, and run `python send_sms.py`.

```python
import os

from wavix import MessageBody, Wavix
from wavix.core.api_error import ApiError

client = Wavix(token=os.environ["WAVIX_API_KEY"])

try:
    message = client.sms_and_mms.messages.send(
        from_=os.environ["WAVIX_FROM"],
        to=os.environ["WAVIX_TO"],
        message_body=MessageBody(text="Hello from Wavix"),
        request_options={"max_retries": 0},
    )
    print(message)
except ApiError as e:
    print(e.status_code, e.body)
```

## Ruby

Add the [`wavix-ruby-sdk`](https://github.com/Wavix/wavix-ruby-sdk#installation) gem to the project, save the code as `send_sms.rb`, and run `ruby send_sms.rb`.

```ruby
require "wavix"

client = Wavix::Client.new(token: ENV.fetch("WAVIX_API_KEY"), max_retries: 0)

begin
  message = client.sms_and_mms.messages.send_(
    from: ENV.fetch("WAVIX_FROM"),
    to: ENV.fetch("WAVIX_TO"),
    message_body: { text: "Hello from Wavix" }
  )
  puts message.to_h
rescue Wavix::Errors::ResponseError => e
  warn "#{e.code} #{e.message}"
end
```

## Go

Save the code as `main.go` in a new Go module, add [`github.com/wavix/wavix-go-sdk/v3`](https://github.com/Wavix/wavix-go-sdk#installation) to the module, and run `go run .`.

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"log"
	"os"

	wavixgo "github.com/wavix/wavix-go-sdk/v3"
	client "github.com/wavix/wavix-go-sdk/v3/client"
	core "github.com/wavix/wavix-go-sdk/v3/core"
	option "github.com/wavix/wavix-go-sdk/v3/option"
	smsandmms "github.com/wavix/wavix-go-sdk/v3/smsandmms"
)

func main() {
	c := client.NewClient(option.WithToken(os.Getenv("WAVIX_API_KEY")), option.WithMaxAttempts(1))
	message, err := c.SmsAndMms.Messages.Send(context.Background(), &smsandmms.SendMessagesRequest{
		From:        os.Getenv("WAVIX_FROM"),
		To:          os.Getenv("WAVIX_TO"),
		MessageBody: &wavixgo.MessageBody{Text: "Hello from Wavix"},
	})
	if err != nil {
		var apiErr *core.APIError
		if errors.As(err, &apiErr) {
			log.Fatalf("Wavix API error %d: %v", apiErr.StatusCode, err)
		}
		log.Fatal(err)
	}
	fmt.Printf("%+v\n", message)
}
```
