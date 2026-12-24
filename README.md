# sp-nobuild

An open source framework for SharePoint Online with **no build step**: vanilla JavaScript, without the SPFx toolchain.

> Status: early-stage idea. There is no usable code yet.

## Goals

- CRUD on SharePoint lists through the REST API
- Simple deployment, with no compilation
- No heavy dependencies
- CSP compliance and security from the start

## Security principles

- No `eval`, `new Function`, or third-party scripts
- List data is treated as text (`textContent`, not `innerHTML`)
- No secrets, tokens, or internal company URLs in the repository
- Writes use the `X-RequestDigest` of the user's session

## Roadmap

1. Minimal list client (read, create, update, delete)
2. Sample page using the client
3. Tests with mocked responses, with no tenant required
4. Docker development environment

## Author

Developed by Yullano Santos.

## License

Released under the [MIT License](LICENSE).
