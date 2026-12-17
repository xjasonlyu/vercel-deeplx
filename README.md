# DeepLX Vercel

Host a serverless translation API on Vercel, powered by the upstream [DLX](https://github.com/OwO-Network/DLX) (formerly
DeepLX) Go implementation.

## Features

- **Serverless by Design**: Built on a serverless architecture for superior scalability and simplicity.
- **Effortless Deployment**: Deploy to Vercel with a single click and minimal configuration.
- **Local Development Support**: Fully supports local development for testing and customization.
- **Upstream DLX Compatibility**: Runs the upstream `DLX` service directly, so the API behaves the same.

## Deploying on Vercel

Deploy your DeepLX translation API by clicking the button below.

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fxjasonlyu%2Fvercel-deeplx)

> After clicking the button, simply follow the prompts to set up the API on Vercel.

## Running Locally

To run/test this API locally, you need to install [Vercel CLI](https://vercel.com/docs/cli) and Go 1.27 or later,
and then run the following commands in your terminal:

```bash
git clone https://github.com/xjasonlyu/vercel-deeplx.git
cd vercel-deeplx
vercel dev
```

This will start a local dev server with the API running on `http://localhost:3000`.

## Environments

| Variable     | Description                                                      | Default |
|--------------|------------------------------------------------------------------|---------|
| `TOKEN`      | Access token to protect your API                                 | `NULL`  |
| `PROXY`      | The http proxy server address                                    | `NULL`  |
| `DL_SESSION` | DeepL Pro OAuth access token (no longer the `dl_session` cookie) | `NULL`  |

The above environment variables are optional and only need to be configured on Vercel when required.
See [variables](https://deeplx.owo.network/install/variables.html) for more details.

## Usage

Once deployed or running locally, you can start making requests to translate text.
For example, make a `POST` request to `/translate` with the following cURL command:

> Replace `https://your-deployment-url` with the actual URL of your Vercel deployment or `http://localhost:3000` if
> you're running locally.

```bash
curl -X POST https://your-deployment-url/translate \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <your_access_token>" \
  -d '{
      "text": "Hello, world!",
      "source_lang": "EN",
      "target_lang": "DE"
  }'
```

`text` can also be an array of strings, in which case `data` in the response is an array in the same order.

For more detailed cURL usage and examples, see [here](https://deeplx.owo.network/integration/curl.html).

## Important Notes

- **Rate Limiting**: Excessive requests may result in temporary blocking by DeepL. Please avoid sending too many
  requests in a short period.
- **Text Length**: Each request is limited to 1,500 characters in total, across all texts.
- **Usage Limitations**: This API is intended for personal or development use. For commercial use, consider subscribing
  to DeepL's official API.
- **No Guarantee**: As this API relies on DeepL's public endpoints, functionality may break if DeepL changes their API.
  Please report issues or contribute fixes if this occurs.

## Auto Update

The **Upstream Sync** workflow only runs on forks. The deploy button above creates a standalone copy instead, so to
receive updates, fork this repository and import your fork into Vercel.

- Enable workflows in the **Actions** tab of your fork first, as GitHub disables them on forks by default.
- The workflow then runs daily. To update right away, run it manually from the **Actions** tab.
- If a sync fails because the update changes workflow files, click **Sync fork** on your fork's main page.

## Credits

- [OwO-Network/DLX](https://github.com/OwO-Network/DLX)
- [bropines/Deeplx-vercel](https://github.com/bropines/Deeplx-vercel)

## Contributing

Contributions are welcome! If you have a suggestion or fix, please fork the repository and submit a PR.

## License

This project is open-sourced under the MIT license. See the [LICENSE](LICENSE) file for more details.
