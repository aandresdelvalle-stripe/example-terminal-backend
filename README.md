# Example Terminal Backend

This is a simple [Sinatra](http://www.sinatrarb.com/) webapp that you can use to run the [Stripe Terminal](https://stripe.com/docs/terminal) example apps. To get started, you can choose from the following options:

1. [Run it on a free Heroku account](#running-on-heroku)
2. [Run it locally on your machine](#running-locally-on-your-machine)
3. [Run it locally via Docker CLI](#running-locally-with-docker)

ℹ️  You also need to obtain your Stripe **secret, test mode** API Key, available in the [Dashboard](https://dashboard.stripe.com/account/apikeys). Note that you must use your secret key, not your publishable key, to set up the backend. For more information on the differences between **secret** and publishable keys, see [API Keys](https://stripe.com/docs/keys). For more information on **test mode**, see [Test and live modes](https://stripe.com/docs/keys#test-live-modes).

## Running the app

### Running on Heroku

1. Set up a free [Heroku account](https://signup.heroku.com).
2. Click the button below to deploy the example backend. You'll be prompted to enter a name for the Heroku application as well as your Stripe API key.
3. Go to the [next steps](#next-steps) in this README for how to use this app

[![Deploy](https://www.herokucdn.com/deploy/button.png)](https://heroku.com/deploy?template=https://github.com/aandresdelvalle-stripe/example-terminal-backend)

### Running locally on your machine

If you prefer running the backend locally, ensure you have the required [Ruby runtime](https://www.ruby-lang.org/en/documentation/installation/) version installed as per the [latest Gemfile in this repo](Gemfile).

You'll also need the correct [Bundler](https://bundler.io/) version, outlined in the [Gemfile.lock](Gemfile.lock) under the `BUNDLED_WITH` directive.

Clone down this repo to your computer, and then follow the steps below:

1. Create a file named `.env` within the newly cloned repo directory and add the following line:
```
STRIPE_TEST_SECRET_KEY={YOUR_API_KEY}
```
2. In your terminal, run `bundle install`
3. Run `ruby web.rb`
4. The example backend should now be running at `http://localhost:4567`
5. Go to the [next steps](#next-steps) in this README for how to use this app

### Running locally with Docker

We have a pre-built Docker image you can run locally if you're into the convenience of containers.

 Install [Docker Desktop](https://www.docker.com/products/docker-desktop) if you don't already have it. Then follow the steps below:

1. In your terminal, run `docker run -e STRIPE_TEST_SECRET_KEY={YOUR_API_KEY} -p 4567:4567 stripe/example-terminal-backend` (replace `{YOUR_API_KEY}` with your own test key)
2. The example backend should now be running at `http://localhost:4567`
3. Go to the [next steps](#next-steps) in this README for how to use this app

---

## Next steps

Next, navigate to one of our example apps. Follow the instructions in the README to set up and run the app. You'll provide the URL of the example backend you just deployed.

| SDK | Example App |
|  :---  |  :---  |
| iOS | https://github.com/stripe/stripe-terminal-ios |
| JavaScript | https://github.com/stripe/stripe-terminal-js-demo |
| Android | https://github.com/stripe/stripe-terminal-android |

⚠️ **Note that this backend is intended for example purposes only**. Because endpoints are not authenticated, you should not use this backend in production.

---

## API Endpoints Reference

This section documents each endpoint in `web.rb`, including the HTTP method, path, and parameters.

### `GET /`

Serves the main HTML page.

| Param | Type   | Required | Description |
|-------|--------|----------|-------------|
| *None* | —      | —        | No parameters. |

---

### `POST /register_reader`

Registers a Verifone P400 reader to your Stripe account.  
[Stripe docs: Register reader](https://stripe.com/docs/terminal/readers/connecting/verifone-p400#register-reader)

| Param             | Type   | Required | Description                          |
|-------------------|--------|----------|--------------------------------------|
| `registration_code` | string | Yes      | Registration code from the reader.   |
| `label`           | string | No       | Label for the reader.                |
| `location`        | string | No       | Stripe Terminal Location ID.         |

---

### `POST /connection_token`

Creates a ConnectionToken so the SDK can use a reader with your Stripe account.  
[Stripe docs: Connection token (JS)](https://stripe.com/docs/terminal/sdk/js#connection-token) · [iOS](https://stripe.com/docs/terminal/sdk/ios#connection-token) · [Android](https://stripe.com/docs/terminal/sdk/android#connection-token)

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| *None* | —    | —        | No parameters. |

**Response:** `{ "secret": "<connection_token_secret>" }`

---

### `POST /create_payment_intent`

Creates a PaymentIntent for Terminal payments.  
[Stripe docs: Terminal payments – create](https://stripe.com/docs/terminal/payments#create)

| Param                  | Type   | Required | Description                                                                 |
|------------------------|--------|----------|-----------------------------------------------------------------------------|
| `amount`              | integer| Yes      | Amount in the smallest currency unit (e.g. cents for USD).                  |
| `currency`            | string | No       | Three-letter ISO currency code. Default: `"usd"`.                           |
| `payment_method_types`| array  | No       | Payment method types. Default: `["card_present"]`.                          |
| `capture_method`      | string | No       | `"manual"` or `"automatic"`. Default: `"manual"`.                           |
| `description`         | string | No       | Description for the PaymentIntent. Default: `"Example PaymentIntent"`.      |
| `payment_method_options` | object | No    | Payment method options. Default: `[]`.                                      |
| `customer`            | string | No       | Stripe Customer ID to attach. Default: `null`.                              |

**Response:** `{ "intent": "<payment_intent_id>", "secret": "<client_secret>" }`

---

### `POST /capture_payment_intent`

Captures a PaymentIntent (for manual capture).  
[Stripe docs: Terminal payments – capture](https://stripe.com/docs/terminal/payments#capture)

| Param               | Type   | Required | Description              |
|---------------------|--------|----------|--------------------------|
| `payment_intent_id` | string | Yes      | ID of the PaymentIntent. |

**Response:** `{ "intent": "<payment_intent_id>", "secret": "<client_secret>" }`

---

### `POST /cancel_payment_intent`

Cancels a PaymentIntent.  
[Stripe docs: Cancel PaymentIntent](https://stripe.com/docs/api/payment_intents/cancel)

| Param               | Type   | Required | Description              |
|---------------------|--------|----------|--------------------------|
| `payment_intent_id` | string | Yes      | ID of the PaymentIntent. |

**Response:** `{ "intent": "<payment_intent_id>", "secret": "<client_secret>" }`

---

### `POST /create_setup_intent`

Creates a SetupIntent (e.g. for saving cards).  
[Stripe docs: Create SetupIntent](https://stripe.com/docs/api/setup_intents/create)

| Param                  | Type   | Required | Description                                      |
|------------------------|--------|----------|--------------------------------------------------|
| `payment_method_types` | array  | No       | Payment method types. Default: `["card_present"]`.|
| `customer`             | string | No       | Stripe Customer ID to attach.                    |
| `description`          | string | No       | Description for the SetupIntent.                 |
| `on_behalf_of`         | string | No       | Connected account ID (for Connect).              |

**Response:** `{ "intent": "<setup_intent_id>", "secret": "<client_secret>" }`

---

### `POST /attach_payment_method_to_customer`

Attaches a PaymentMethod to a Customer (looks up or creates customer `example@test.com`).  
[Stripe docs: Read reusable card](https://stripe.com/docs/terminal/payments/saving-cards#read-reusable-card)

| Param              | Type   | Required | Description           |
|--------------------|--------|----------|-----------------------|
| `payment_method_id`| string | Yes      | Stripe PaymentMethod ID. |

**Response:** Full Stripe `payment_method` object (JSON).

---

### `GET /list_locations`

Lists the first 100 Terminal locations.  
[Stripe docs: Terminal locations](https://stripe.com/docs/api/terminal/locations)

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| *None* | —    | —        | No parameters. |

**Response:** JSON array of location objects.

---

### `POST /create_location`

Creates a Terminal location.  
[Stripe docs: Terminal locations](https://stripe.com/docs/api/terminal/locations)

| Param          | Type   | Required | Description                    |
|----------------|--------|----------|--------------------------------|
| `display_name` | string | Yes      | Display name for the location. |
| `address`      | object | Yes      | Address object for the location. |

**Response:** Full Stripe `location` object (JSON).

