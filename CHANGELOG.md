# Changelog

Generated from Git history by `python scripts/generate_changelog.py`.
Each release lists its non-merge commits, newest first, except commits
that change only CHANGELOG.md; dates are tag dates in UTC.

## [3.9.1](https://github.com/call518/MCP-Ambari-API/compare/3.9.0...3.9.1) - 2026-12-05

- fix(http): run streamable-http transport in stateless mode ([7ca98bb](https://github.com/call518/MCP-Ambari-API/commit/7ca98bb65004f1769d59dd6454aa0d9572628f60))

## [3.9.0](https://github.com/call518/MCP-Ambari-API/compare/3.8.9...3.9.0) - 2026-11-28

- feat!: enable read-only mode by default ([9eec3bb](https://github.com/call518/MCP-Ambari-API/commit/9eec3bbf6cfd04b841cbceebcde6101ea0eecdfb))
- fix(release): list release note commits newest first ([cd0aa31](https://github.com/call518/MCP-Ambari-API/commit/cd0aa317327ae9ba3b518cdea6dfc8463d22c2b4))

## [3.8.9](https://github.com/call518/MCP-Ambari-API/compare/3.8.8...3.8.9) - 2026-11-28

- feat!: split tools into get\_\*/set\_\* with read-only mode ([2bbc53e](https://github.com/call518/MCP-Ambari-API/commit/2bbc53e9bf80a905b69a337c7f0c3414163e3218))
- docker(deps): bump rockylinux from 9.3 to 10.3 ([89943bb](https://github.com/call518/MCP-Ambari-API/commit/89943bb61de806b9e98900b4d9910a8486699a5e))
- ci(deps): bump actions/setup-node from 6 to 7 ([51a850a](https://github.com/call518/MCP-Ambari-API/commit/51a850af5a17f1e6fed2ec953733915489a87011))
- ci(deps): bump dnspython from 2.9.0 to 2.9.2 ([9396019](https://github.com/call518/MCP-Ambari-API/commit/9396019592622b737d5592000e3af4c270cb432f))
- ci(deps): bump opentelemetry-api from 1.45.1 to 1.45.2 ([6770b33](https://github.com/call518/MCP-Ambari-API/commit/6770b33742296ae9e8d7ec117659f2c6e4719d1f))

## [3.8.8](https://github.com/call518/MCP-Ambari-API/compare/3.8.7...3.8.8) - 2026-11-13

- Update MCPB Display Name ([ce3fd62](https://github.com/call518/MCP-Ambari-API/commit/ce3fd62a0b95081abfb46000f6e9fbb26de0475b))
- Update AGENTS.md ([13ae94f](https://github.com/call518/MCP-Ambari-API/commit/13ae94f54e9d7b1f9f6c28110dc4edee02e80b6e))

## [3.8.7](https://github.com/call518/MCP-Ambari-API/compare/3.8.6...3.8.7) - 2026-11-12

- refactor!: replace prompt template with MCP server instructions ([c30f470](https://github.com/call518/MCP-Ambari-API/commit/c30f4700fc0b5f1bd2dd8ed9004885d304591e5b))

## [3.8.6](https://github.com/call518/MCP-Ambari-API/compare/3.8.5...3.8.6) - 2026-11-11

- docs(mcpb): show environment variables in configuration labels ([c2ba818](https://github.com/call518/MCP-Ambari-API/commit/c2ba8182fd36d3306655252dafaf17a9afc4b0ed))

## [3.8.5](https://github.com/call518/MCP-Ambari-API/compare/3.8.4...3.8.5) - 2026-11-11

- fix(mcpb): pin Python runtime to 3.12 ([468cc4a](https://github.com/call518/MCP-Ambari-API/commit/468cc4a5d67180399b95e28a0a497fb266ca8a6d))
- Update .env.example ([433f6e6](https://github.com/call518/MCP-Ambari-API/commit/433f6e66c55c54e4ae9a913afd893c1fb6c37124))
- Update .env.example ([488ad8e](https://github.com/call518/MCP-Ambari-API/commit/488ad8e81a35860951c45b925bd7d56564453648))

## [3.8.4](https://github.com/call518/MCP-Ambari-API/compare/3.8.3...3.8.4) - 2026-11-11

- docs: clarify OpenWebUI provider and tool connection setup ([929b5d4](https://github.com/call518/MCP-Ambari-API/commit/929b5d4f079e6416adb53987669980c6e9611726))
- Update docker-compose.yml ([74cd1c2](https://github.com/call518/MCP-Ambari-API/commit/74cd1c279718e390c4cead8fc650da7ac3d43681))
- Update docker-compose.yml ([99a7bf4](https://github.com/call518/MCP-Ambari-API/commit/99a7bf436fb77b92c04353ba7512b236e19dc4e4))

## [3.8.3](https://github.com/call518/MCP-Ambari-API/compare/3.8.2...3.8.3) - 2026-11-11

- feat: add MCPB packaging and harden deployment defaults ([d878178](https://github.com/call518/MCP-Ambari-API/commit/d878178647e25c54110240aa21b0d0ba4180bb21))
- ci(deps): bump dnspython from 2.8.0 to 2.9.0 ([1285322](https://github.com/call518/MCP-Ambari-API/commit/1285322a3f583252dbe1d01d5f112c42702ea908))
- ci(deps): bump authlib from 1.6.12 to 1.9.1 ([2dc23da](https://github.com/call518/MCP-Ambari-API/commit/2dc23da5b324ebf64362afdc5aee6848ac286352))

## [3.8.2](https://github.com/call518/MCP-Ambari-API/compare/3.8.1...3.8.2) - 2026-10-25

- fix(deps): upgrade setuptools to 84.2.1 ([25c262f](https://github.com/call518/MCP-Ambari-API/commit/25c262fa915008ff2e29e8276423a061ec90dd6a))
- ci(deps): bump filelock from 3.24.3 to 4.2.1 ([941a322](https://github.com/call518/MCP-Ambari-API/commit/941a32201a2483651e08e222746401538aa46285))
- ci(deps): bump virtualenv from 21.14.9 to 21.14.13 ([9177035](https://github.com/call518/MCP-Ambari-API/commit/9177035a90ae8f06483c19de9c7569f231c0a0a2))
- ci(deps): bump fastmcp from 3.2.0 to 3.4.10 ([f801521](https://github.com/call518/MCP-Ambari-API/commit/f8015213c02136e3b2a5b3c6072a34cdcc285ab9))

## [3.8.1](https://github.com/call518/MCP-Ambari-API/compare/3.8.0...3.8.1) - 2026-10-24

- docs: remove tag-based publishing and release instructions from README ([7cc1a6f](https://github.com/call518/MCP-Ambari-API/commit/7cc1a6fd302ab97994c49354abe238e4049873fd))

## [3.8.0](https://github.com/call518/MCP-Ambari-API/compare/3.7.9...3.8.0) - 2026-10-24

- ci: publish GitHub Releases after tag-based package deployment ([952ca1f](https://github.com/call518/MCP-Ambari-API/commit/952ca1f600ad63a1da7aaae8bf6446b7f6feaf8b))
- fix(deps): upgrade certifi to 2026.10.23 to address compromised CA keys ([bc393d0](https://github.com/call518/MCP-Ambari-API/commit/bc393d0481deb4f224fdf37904cb499a51083454))
- ci(deps): bump opentelemetry-api from 1.39.1 to 1.45.1 ([8ca74b3](https://github.com/call518/MCP-Ambari-API/commit/8ca74b3195ca3c8b72bd7cd3973b0841d148638c))
- ci(deps): bump virtualenv from 21.7.13 to 21.14.9 ([aa1876f](https://github.com/call518/MCP-Ambari-API/commit/aa1876f8edc72316cc21ac897869084100e958b2))
- ci(deps): bump aiohttp from 3.14.3 to 3.14.4 ([4c8e2d8](https://github.com/call518/MCP-Ambari-API/commit/4c8e2d87e2c05669715d4b4a03e4e7bef24988cd))
- ci(deps): bump mcp from 1.28.1 to 1.30.0 ([a168093](https://github.com/call518/MCP-Ambari-API/commit/a16809381e5701145b3031b04328dde311b42d96))

## [3.7.9](https://github.com/call518/MCP-Ambari-API/compare/3.7.8...3.7.9) - 2026-10-09

- ci(deps): bump virtualenv from 21.0.0 to 21.7.13 ([d0a0aa5](https://github.com/call518/MCP-Ambari-API/commit/d0a0aa59334c0ca3bcadac428addb478df4f3500))
- ci(deps): bump pyjwt from 2.13.0 to 2.15.0 ([d61bbac](https://github.com/call518/MCP-Ambari-API/commit/d61bbace99ac84e0a035a0d7593180432a520e38))
- ci(deps): bump urllib3 from 2.7.0 to 2.8.0 ([c23769b](https://github.com/call518/MCP-Ambari-API/commit/c23769b48322a68f334da322fa47e5d7d151f481))
- ci(deps): bump anyio from 4.11.0 to 4.14.2 ([1d9834e](https://github.com/call518/MCP-Ambari-API/commit/1d9834e881f3e99298988396e8a54eac5f2eb0c2))
- Fix DeepWiki Badge Image ([1030d3d](https://github.com/call518/MCP-Ambari-API/commit/1030d3d8ba2b8524d958d6be16899f82e8f7c38d))

## [3.7.8](https://github.com/call518/MCP-Ambari-API/compare/3.7.7...3.7.8) - 2026-09-14

- fix: update setuptools to resolve Dependabot alert #88 ([6674bb4](https://github.com/call518/MCP-Ambari-API/commit/6674bb4c60d8cb16a8d34854fecde99464babf8c))
- ci(deps): bump cryptography from 48.0.1 to 50.0.0 ([25c467b](https://github.com/call518/MCP-Ambari-API/commit/25c467b0de7bea3207df0df314dabd61aa4029f0))
- ci(deps): bump aiohttp from 3.14.1 to 3.14.3 ([e7e7115](https://github.com/call518/MCP-Ambari-API/commit/e7e7115c0b6f05fb310a9c93416a7689e0977aa8))
- ci(deps): bump actions/setup-python from 6 to 7 ([aa5b2c9](https://github.com/call518/MCP-Ambari-API/commit/aa5b2c9b09b10bd3f8d8ef75e6e18c7698053325))
- ci(deps): bump mcp from 1.26.0 to 1.28.1 ([ebf8157](https://github.com/call518/MCP-Ambari-API/commit/ebf81570ffc7f65e6f015fb52c761348d11012f7))

## [3.7.7](https://github.com/call518/MCP-Ambari-API/compare/3.7.6...3.7.7) - 2026-07-09

- Fix/Update - hdfs dfsadmin report 실행시, Ambari-Metrics 서비스 무응답시, Fallback 기능 활성화. ([38d92ab](https://github.com/call518/MCP-Ambari-API/commit/38d92ab6ef29e6de54cee1229042e6f191232067))

## [3.7.6](https://github.com/call518/MCP-Ambari-API/compare/3.7.5...3.7.6) - 2026-07-04

- ci(deps): bump actions/checkout from 6 to 7 ([514802c](https://github.com/call518/MCP-Ambari-API/commit/514802ca03bafef279991accbabccbbdf605b4fb))
- Bump aiohttp from 3.13.4 to 3.14.1 ([1b778b3](https://github.com/call518/MCP-Ambari-API/commit/1b778b3c1ad486e9fa5fdd8c9c7dac996a101719))
- Bump starlette from 0.49.1 to 1.3.1 ([842fc51](https://github.com/call518/MCP-Ambari-API/commit/842fc511869625aa3cecc7112fee689713131d49))
- Bump cryptography from 46.0.7 to 48.0.1 ([8d61dce](https://github.com/call518/MCP-Ambari-API/commit/8d61dced19c8eac69e7dd6466b644df068625ee6))
- Bump python-multipart from 0.0.26 to 0.0.31 ([f6a46f9](https://github.com/call518/MCP-Ambari-API/commit/f6a46f91687c2b6f5e39a0584285da10e2ec68db))
- Bump pyjwt from 2.12.0 to 2.13.0 ([1b28c91](https://github.com/call518/MCP-Ambari-API/commit/1b28c9158e511739c646933300d74c1f5f588612))
- Bump idna from 3.10 to 3.15 ([12a4961](https://github.com/call518/MCP-Ambari-API/commit/12a49616ccae46c947098f1fc1cb24c09f153478))
- Bump authlib from 1.6.11 to 1.6.12 ([4979c12](https://github.com/call518/MCP-Ambari-API/commit/4979c1274f79cbd71a27a988a070018828d3dbb7))
- Bump urllib3 from 2.6.3 to 2.7.0 ([7d7ac4e](https://github.com/call518/MCP-Ambari-API/commit/7d7ac4ea0b2af4827f95930e395ea44688ea167b))

## [3.7.5](https://github.com/call518/MCP-Ambari-API/compare/3.7.4...3.7.5) - 2026-04-30

- Update versioning configuration in pyproject.toml for clarity and functionality - Enhanced comments for version\_scheme and local\_scheme options - Set local\_scheme to "node-and-date" and fallback\_version to "0.0.0" - Affected file: pyproject.toml ([ce2b430](https://github.com/call518/MCP-Ambari-API/commit/ce2b430e13ff728b4aba43927dba17e98c6504f6))
- Remove verified badge from README.md for cleaner presentation ([d68b215](https://github.com/call518/MCP-Ambari-API/commit/d68b2152bbcdc25b47dce9085c886b80dc8b8754))
- Remove smithery badge from README.md for cleaner presentation ([88d5fc9](https://github.com/call518/MCP-Ambari-API/commit/88d5fc94679878236051b803f27e168b41ba3177))

## [3.7.4](https://github.com/call518/MCP-Ambari-API/compare/3.7.3...3.7.4) - 2026-04-28

- Add get\_request\_tasks tool for detailed task breakdown and update documentation ([4e73539](https://github.com/call518/MCP-Ambari-API/commit/4e73539529cd54252e15d6b92dac71da641e5fcb))
- Update pre-commit dependency version in pyproject.toml to 4.6.0 ([b8ea9c5](https://github.com/call518/MCP-Ambari-API/commit/b8ea9c5ad150b26a31edfaaadf95316a8f9741a6))
- Remove commented-out step for replacing mcp-config.json in PyPI publish workflow ([328b4a3](https://github.com/call518/MCP-Ambari-API/commit/328b4a34227eb08ad9a4b1c0978fd15392e9885a))

## [3.7.3](https://github.com/call518/MCP-Ambari-API/compare/3.7.2...3.7.3) - 2026-04-25

- Update PyPI publish workflow and dependencies in pyproject.toml and uv.lock ([50697ea](https://github.com/call518/MCP-Ambari-API/commit/50697ea145e3ea853166ad6bcef1c3c557371206))

## [3.7.2](https://github.com/call518/MCP-Ambari-API/compare/3.7.1...3.7.2) - 2026-04-23

- Bump python-dotenv from 1.1.1 to 1.2.2 ([c51b8b0](https://github.com/call518/MCP-Ambari-API/commit/c51b8b0fcab78cd5534f64815b2420bba52b56d2))

## [3.7.1](https://github.com/call518/MCP-Ambari-API/compare/3.7.0...3.7.1) - 2026-04-17

- Bump authlib from 1.6.9 to 1.6.11 ([e11f072](https://github.com/call518/MCP-Ambari-API/commit/e11f072f54b9db515fdde19d7b31cdfdc53d341e))
- Bump python-multipart from 0.0.22 to 0.0.26 ([e4dc014](https://github.com/call518/MCP-Ambari-API/commit/e4dc0146d686d7f7cd543ea0b1bad02fdf411d09))

## [3.7.0](https://github.com/call518/MCP-Ambari-API/compare/3.6.9...3.7.0) - 2026-04-14

- Bump cryptography from 46.0.5 to 46.0.7 ([ebc2f41](https://github.com/call518/MCP-Ambari-API/commit/ebc2f41c80fbb305d94b6f6a0f85982582ad9cba))
- Bump aiohttp from 3.13.3 to 3.13.4 ([74637fb](https://github.com/call518/MCP-Ambari-API/commit/74637fb5901ad8afc1fe25c0193757f16cb8d6c7))
- Bump fastmcp from 2.14.2 to 3.2.0 ([e3fa839](https://github.com/call518/MCP-Ambari-API/commit/e3fa839c98956dc35603f0e7bf44859a4276fe54))
- Bump pygments from 2.19.2 to 2.20.0 ([701b138](https://github.com/call518/MCP-Ambari-API/commit/701b138dfcc929889ce1c6771d306b446fab6c96))
- Bump requests from 2.32.5 to 2.33.0 ([fe55324](https://github.com/call518/MCP-Ambari-API/commit/fe55324540dcaeb2eb14ed91bedb1523cc166049))

## [3.6.9](https://github.com/call518/MCP-Ambari-API/compare/3.6.8...3.6.9) - 2026-03-18

- Bump authlib from 1.6.7 to 1.6.9 ([4a1418d](https://github.com/call518/MCP-Ambari-API/commit/4a1418d015e9e00920fca052cbcf9b0e2c74a1b5))
- Bump fastmcp from 2.14.0 to 2.14.2 ([cb21172](https://github.com/call518/MCP-Ambari-API/commit/cb21172db9c6cb81a0170546a93610e25929ca32))

## [3.6.8](https://github.com/call518/MCP-Ambari-API/compare/3.6.7...3.6.8) - 2026-03-15

- Bump pyjwt from 2.11.0 to 2.12.0 ([d8d8d71](https://github.com/call518/MCP-Ambari-API/commit/d8d8d71957dce2258d7108ae0422d62d1f7130e2))

## [3.6.7](https://github.com/call518/MCP-Ambari-API/compare/3.6.5...3.6.7) - 2026-03-09

- Bump authlib from 1.6.6 to 1.6.7 ([dac0f57](https://github.com/call518/MCP-Ambari-API/commit/dac0f5753cee4b396d45e5a7a576335288a3886a))
- ci(deps): bump actions/download-artifact from 7 to 8 ([79ae213](https://github.com/call518/MCP-Ambari-API/commit/79ae2134e327d5672ebb94c55e010b6fa9eb7f36))
- ci(deps): bump actions/upload-artifact from 6 to 7 ([098adb4](https://github.com/call518/MCP-Ambari-API/commit/098adb4c85cbbfebe8e3bcb077e307bd56ff3ea3))
- Update .gitignore to exclude swap files and improve environment cleanliness ([1186c32](https://github.com/call518/MCP-Ambari-API/commit/1186c320775c9ba87cd5aecd4441d9d9c1544319))

## [3.6.5](https://github.com/call518/MCP-Ambari-API/compare/3.6.4...3.6.5) - 2026-02-25

- Add AMS availability check to metrics retrieval functions in mcp\_main.py and functions.py ([39b4b17](https://github.com/call518/MCP-Ambari-API/commit/39b4b175d0b555473fb6e47ddf52891d9cc7f946))

## [3.6.4](https://github.com/call518/MCP-Ambari-API/compare/3.6.3...3.6.4) - 2026-02-25

- Update dependencies in pyproject.toml and uv.lock to include pre-commit and additional packages ([b62a2f6](https://github.com/call518/MCP-Ambari-API/commit/b62a2f6c326b8b7b3005baa033aacd14ff699e50))
- Refactor authentication handling in mcp\_main.py for improved clarity and configurability ([8c28d25](https://github.com/call518/MCP-Ambari-API/commit/8c28d25acdd501cac27f84e1abb6177ab1ccc37c))

## [3.6.3](https://github.com/call518/MCP-Ambari-API/compare/3.6.2...3.6.3) - 2026-02-18

- ISSUE-#15 - Add host component control tools for starting, stopping, and restarting components in mcp\_main.py ([12e7656](https://github.com/call518/MCP-Ambari-API/commit/12e76562a7dba0bfb22abde74e4f1dbd9b5ebe93))

## [3.6.2](https://github.com/call518/MCP-Ambari-API/compare/3.6.1...3.6.2) - 2026-02-18

- ISSUE-#15 - Enhance service component reporting with detailed instance state breakdown in mcp\_main.py ([8634346](https://github.com/call518/MCP-Ambari-API/commit/8634346b83981fbf18bea9e32af95d881e9cbf04))

## [3.6.1](https://github.com/call518/MCP-Ambari-API/compare/3.6.0...3.6.1) - 2026-02-18

- Bump starlette from 0.48.0 to 0.49.1 ([a8eaec4](https://github.com/call518/MCP-Ambari-API/commit/a8eaec4a02feeea93c1483892377aa6f046c052d))
- Bump fastmcp from 2.12.3 to 2.14.0 ([42ab18f](https://github.com/call518/MCP-Ambari-API/commit/42ab18f6869d4bff83650559636b0eedcc466dab))
- Bump mcp from 1.14.1 to 1.23.0 ([9d2a853](https://github.com/call518/MCP-Ambari-API/commit/9d2a853d1941fb9be62bbcefd6d29025e9b4c0e7))

## [3.6.0](https://github.com/call518/MCP-Ambari-API/compare/3.5.9...3.6.0) - 2026-02-18

- Add 'X-Requested-By' header to Ambari API requests in functions.py ([5e38566](https://github.com/call518/MCP-Ambari-API/commit/5e385668e2ec5161318a4c73724274f8fe29ccc1))

## [3.5.9](https://github.com/call518/MCP-Ambari-API/compare/3.5.8...3.5.9) - 2026-02-18

- Bump aiohttp from 3.12.15 to 3.13.3 ([de317b1](https://github.com/call518/MCP-Ambari-API/commit/de317b111e52dcb1a0e14e77617d3e5fefc7d1ce))
- Bump urllib3 from 2.5.0 to 2.6.3 ([8241017](https://github.com/call518/MCP-Ambari-API/commit/82410172eb0f24742916c028b17a114e554fe22b))
- Bump authlib from 1.6.4 to 1.6.6 ([7ad9041](https://github.com/call518/MCP-Ambari-API/commit/7ad9041396b86a98f4c81b698833b9fb3fb75429))
- Bump werkzeug from 3.1.1 to 3.1.5 ([9a06693](https://github.com/call518/MCP-Ambari-API/commit/9a0669317da9f5580739aba515e9a55461fb99ab))
- Bump python-multipart from 0.0.20 to 0.0.22 ([aa8f5ce](https://github.com/call518/MCP-Ambari-API/commit/aa8f5ce65b5a713efbb1e46115cdecb6ccdc6e7e))
- Bump cryptography from 46.0.1 to 46.0.5 ([59b8579](https://github.com/call518/MCP-Ambari-API/commit/59b8579be72f39570f03a7af1783c79c1f15f3e5))

## [3.5.8](https://github.com/call518/MCP-Ambari-API/compare/3.5.7...3.5.8) - 2026-02-18

- feat: update hdfs\_dfadmin\_report to fetch DataNode metrics with improved JSON parsing ([32fe6bc](https://github.com/call518/MCP-Ambari-API/commit/32fe6bc9c94de56ab640b455faca75988b7dcbb1))

## [3.5.7](https://github.com/call518/MCP-Ambari-API/compare/3.5.6...3.5.7) - 2026-02-18

- feat: enhance hdfs\_dfadmin\_report with asyncio for improved metric fetching ([ff0e159](https://github.com/call518/MCP-Ambari-API/commit/ff0e159b534597c8c06e924dba22bbbca8829529))

## [3.5.6](https://github.com/call518/MCP-Ambari-API/compare/3.5.5...3.5.6) - 2026-02-18

- Fix - 'hdfs dfsadmin -report' 실행 결과 오류 수정. ([71c4458](https://github.com/call518/MCP-Ambari-API/commit/71c445823db28467999f384d64289326084aa9ba))

## [3.5.5](https://github.com/call518/MCP-Ambari-API/compare/3.5.4...3.5.5) - 2026-02-12

- feat(pre-commit): add gitleaks configuration for secret scanning in .pre-commit-config.yaml ([a607438](https://github.com/call518/MCP-Ambari-API/commit/a6074385c2c924a73a481abdc494d96bb30483c8))

## [3.5.4](https://github.com/call518/MCP-Ambari-API/compare/3.5.3...3.5.4) - 2026-01-27

- fix(docker): update OpenWebUI image version to 0.7.2 in docker-compose.yml and add configuration note in README.md ([52e60b1](https://github.com/call518/MCP-Ambari-API/commit/52e60b19f9d98ae2df21404680902c3f0d13f9de))

## [3.5.3](https://github.com/call518/MCP-Ambari-API/compare/3.5.2...3.5.3) - 2026-01-27

- fix(docker): streamline image build and tagging process in build-mcp-server-docker-image.sh and build-mcpo-server-docker-image.sh ([19d839a](https://github.com/call518/MCP-Ambari-API/commit/19d839a02db099375cc53f6bde4fdb048c307a9a))

## [3.5.2](https://github.com/call518/MCP-Ambari-API/compare/3.5.1...3.5.2) - 2025-12-16

- ci(deps): bump actions/download-artifact from 6 to 7 ([085f8d5](https://github.com/call518/MCP-Ambari-API/commit/085f8d59b5ce4ecd2424b77c049248fe1df2eaab))
- ci(deps): bump actions/upload-artifact from 5 to 6 ([5dfe452](https://github.com/call518/MCP-Ambari-API/commit/5dfe45257d06b833a92d8bab48a1748553d8f604))
- ci(deps): bump actions/checkout from 5 to 6 ([8bcf3a4](https://github.com/call518/MCP-Ambari-API/commit/8bcf3a45e14d23d79b43575487c619723cceef9d))
- Add Buy Me a Coffee funding option ([3f8da20](https://github.com/call518/MCP-Ambari-API/commit/3f8da20a9fcc1a2af6bf549894266205879f8b39))

## [3.5.1](https://github.com/call518/MCP-Ambari-API/compare/3.5.0...3.5.1) - 2025-10-27

- ci(deps): bump actions/download-artifact from 5 to 6 ([a960165](https://github.com/call518/MCP-Ambari-API/commit/a96016512dd7a0226e94d1b65e5fe8fb01fa965a))
- ci(deps): bump actions/upload-artifact from 4 to 5 ([8775c22](https://github.com/call518/MCP-Ambari-API/commit/8775c22432697c3aa4795e67ae1179a73c691a17))

## [3.5.0](https://github.com/call518/MCP-Ambari-API/compare/3.4.6...3.5.0) - 2025-10-04

- Update Name of MCP-Server : ambari-api --\> mcp-ambari-api ([3c623f3](https://github.com/call518/MCP-Ambari-API/commit/3c623f343e4ca235e320801bd144071e03a4087f))

## [3.4.6](https://github.com/call518/MCP-Ambari-API/compare/3.4.5...3.4.6) - 2025-10-04

- OpenWebUI 도커이미지 버전 고정 :  main -\> 0.6.22 ([4a664e2](https://github.com/call518/MCP-Ambari-API/commit/4a664e23c37fd3532eed96fd07de4eba4db9927d))
- Update .github/copilot-instructions.md ([d0ca874](https://github.com/call518/MCP-Ambari-API/commit/d0ca87412b733f110d5f1f3a0f1c4a1b40cef01a))
- BugFix - hdfs dfsadmin 보고서 요청 처리시 Host 메트릭 수집 케이스에 부정확한 메트릭 포함된 항목들 제거 ([3dc77e8](https://github.com/call518/MCP-Ambari-API/commit/3dc77e8dcf1aa042c6f308cc86889ac35ff54f26))
- Update prompt\_template.md (Language  to EN) ([502d3be](https://github.com/call518/MCP-Ambari-API/commit/502d3be15c9d9fbd5bb79d16c1728b69c7783027))
- Update README.md ([6604e8a](https://github.com/call518/MCP-Ambari-API/commit/6604e8a95cf938db93519226f02bbe9e26d71379))

## [3.4.5](https://github.com/call518/MCP-Ambari-API/compare/3.4.3...3.4.5) - 2025-09-25

- \[BUGFIX\] MCP Resources 동작 정상화 - @mcp.resource("ambari-metrics://catalog/{selector}") ([7b04fed](https://github.com/call518/MCP-Ambari-API/commit/7b04fedd30399b926baf303e32a114a37d8f09cc))

## [3.4.3](https://github.com/call518/MCP-Ambari-API/compare/3.4.2...3.4.3) - 2025-09-25

- Update/Add Screenshots in README.md ([40943fc](https://github.com/call518/MCP-Ambari-API/commit/40943fcf262d08be00b990b9c6d8f11a9c384a13))
- Update REAMDE.md - Features ([fe37fb3](https://github.com/call518/MCP-Ambari-API/commit/fe37fb38e97e306ce29952e897d94457e1acde13))

## [3.4.2](https://github.com/call518/MCP-Ambari-API/compare/3.4.1...3.4.2) - 2025-09-25

- Update REAMDE.md - Features ([2a2b092](https://github.com/call518/MCP-Ambari-API/commit/2a2b092e1f3f5c95c9781449448ef61e93f14ba3))

## [3.4.1](https://github.com/call518/MCP-Ambari-API/compare/3.4.0...3.4.1) - 2025-09-25

- Update REAMDE.md - Features ([65534b4](https://github.com/call518/MCP-Ambari-API/commit/65534b4708c6522c6c03e71fd797189316a79838))

## [3.4.0](https://github.com/call518/MCP-Ambari-API/compare/3.3.4...3.4.0) - 2025-09-25

- \[UPDATE\] AMS(Ambari Metrics Service) 처리 로직 개편 : 사전 정의 및 하드코딩된 Catalog 방식(metrics\_catalog.py) 에서 Metadata(6188) 실시간 조회 및 필터링 방식으로 정확도/효율성/유연성 향상 및 appId 처리 로직 고도화 ([0c8887e](https://github.com/call518/MCP-Ambari-API/commit/0c8887e5789875b4537dfa6467cb0223ecfabf4c))
- \[UPDATE\] AMS(Ambari Metrics Service) 처리 로직 개편 : 사전 정의 및 하드코딩된 Catalog 방식(metrics\_catalog.py) 에서 Metadata(6188) 실시간 조회 및 필터링 방식으로 정확도/효율성/유연성 향상 ([cc6a272](https://github.com/call518/MCP-Ambari-API/commit/cc6a2724da98bea7a61108b8be35247d373020eb))
- Update README.md - Adding Custom Tools ([5a0865a](https://github.com/call518/MCP-Ambari-API/commit/5a0865a102f763ad3e4a28faf932765c9778b1c2))
- Update Badges ([e1c52e6](https://github.com/call518/MCP-Ambari-API/commit/e1c52e6598a5d75ce438117b39fcc5cb3789ad54))
- Add PyPi Badges ([b4c46a9](https://github.com/call518/MCP-Ambari-API/commit/b4c46a9c8d3084b4eee0e258b0aedbf525864ddb))

## [3.3.4](https://github.com/call518/MCP-Ambari-API/compare/3.3.3...3.3.4) - 2025-09-24

- Remove Smithery.ai ([314ab15](https://github.com/call518/MCP-Ambari-API/commit/314ab15039e32beeef9d09949d45c1849a202907))

## [3.3.3](https://github.com/call518/MCP-Ambari-API/compare/3.3.2...3.3.3) - 2025-09-24

- Update smithery.yaml ([45e48ac](https://github.com/call518/MCP-Ambari-API/commit/45e48ac1750e2af6f65ccfef33ef05eda62aaad3))

## [3.3.2](https://github.com/call518/MCP-Ambari-API/compare/3.3.1...3.3.2) - 2025-09-24

- Smithery.ai 배포 추가 ([93dde2c](https://github.com/call518/MCP-Ambari-API/commit/93dde2ce7aa4dd6b442932f8367a9dea610b4c46))
- Testing Smithery.ai ([d70c0ea](https://github.com/call518/MCP-Ambari-API/commit/d70c0ea0bc3b50e7527df87931b430f134068e76))

## [3.3.1](https://github.com/call518/MCP-Ambari-API/compare/3.3.0...3.3.1) - 2025-09-24

- Upgrade Runtime Python Version : 3.11 -\> 3.12 ([4eb461b](https://github.com/call518/MCP-Ambari-API/commit/4eb461ba74ee92c3540dad89241038ba5a78f7ec))

## [3.3.0](https://github.com/call518/MCP-Ambari-API/compare/3.2.1...3.3.0) - 2025-09-24

- Upgrade Runtime Python Version : 3.11 -\> 3.12 ([94dfcd2](https://github.com/call518/MCP-Ambari-API/commit/94dfcd27f87e6d69ccf0eb0116ccfbdf4d915ce6))

## [3.2.1](https://github.com/call518/MCP-Ambari-API/compare/3.2.0...3.2.1) - 2025-09-23

- Ambair Metrics 모니터링 방식 변경/개선 및 코드 간소화 ([2025133](https://github.com/call518/MCP-Ambari-API/commit/2025133342806fc069af83ca4f6812a7c72061e7))
- Ambair Metrics 모니터링 방식 변경/개선 및 코드 간소화 ([cc0633c](https://github.com/call518/MCP-Ambari-API/commit/cc0633c7b1559f73b4bbabd34fcadedebde9941f))

## [3.2.0](https://github.com/call518/MCP-Ambari-API/compare/3.1.3...3.2.0) - 2025-09-23

- Ambari Metrics 로직 변경 - 자동 metricname 매칭 방식 제거하고 문자열 100% 매칭 방식으로 정확도 우선 방식으로 변경 ([a5017a1](https://github.com/call518/MCP-Ambari-API/commit/a5017a169353ed687c735e713d9e0c49f9d2208e))

## [3.1.3](https://github.com/call518/MCP-Ambari-API/compare/3.1.2...3.1.3) - 2025-09-23

- JVM heap 관련 메트릭 Set 구성 및 조회 기능 추가/개선 ([0c75c08](https://github.com/call518/MCP-Ambari-API/commit/0c75c086587c63d0620554a15dc153bdc34249a8))

## [3.1.2](https://github.com/call518/MCP-Ambari-API/compare/3.1.1...3.1.2) - 2025-09-23

- Ambari Metric API의 Precision 기본값 적용 ([8d7ed7b](https://github.com/call518/MCP-Ambari-API/commit/8d7ed7b2a4be769c0fe88045081f036c05d5013e))
- datanode 메트릭 요청/답변 유연화 (다중 호스트/메트릭 처리 지원) 및 dfs.datanode의 Blocks 관련 메트릭 항목 추가/보완 ([d944e0c](https://github.com/call518/MCP-Ambari-API/commit/d944e0c1d89f8833b8b2741026fd05db759b186c))

## [3.1.1](https://github.com/call518/MCP-Ambari-API/compare/3.1.0...3.1.1) - 2025-09-23

- Update README.md for hdfs\_dfsadmin\_report ([b399797](https://github.com/call518/MCP-Ambari-API/commit/b39979721ba300e8affd840e9db318ad930408bc))

## [3.1.0](https://github.com/call518/MCP-Ambari-API/compare/3.0.0...3.1.0) - 2025-09-23

- "hdfs dfsadmin -report" CLI 대응 tool 추가 : hdfs\_dfadmin\_report ([be8928e](https://github.com/call518/MCP-Ambari-API/commit/be8928eb242e53a79275f9644e74533e74dc8f72))

## [3.0.0](https://github.com/call518/MCP-Ambari-API/compare/2.3.3...3.0.0) - 2025-09-23

- \[UPGRADE\] Ambari Metric 데이터 조회 기능 추가 ([c28f774](https://github.com/call518/MCP-Ambari-API/commit/c28f7745195f81cc31b4ffb7762f3037be54cbcc))

## [2.3.3](https://github.com/call518/MCP-Ambari-API/compare/2.3.2...2.3.3) - 2025-09-20

- Update docerk-compose : Add "env\_file: .env" ([49e34fe](https://github.com/call518/MCP-Ambari-API/commit/49e34feacab008cc626ad03c748a3a5841a7d964))

## [2.3.2](https://github.com/call518/MCP-Ambari-API/compare/2.3.1...2.3.2) - 2025-09-19

- scripts/mcp-server-docker-cmd.sh 환경변수 출력 업데이트 ([7ad6ee2](https://github.com/call518/MCP-Ambari-API/commit/7ad6ee2d9199e65529534fcc5211ab00ec34a7b6))
- Update README.md ([a5b9056](https://github.com/call518/MCP-Ambari-API/commit/a5b905606d93f38b38f08d5cd2a23f44e49e909b))
- Update README.md ([9a27ddf](https://github.com/call518/MCP-Ambari-API/commit/9a27ddf8cc95f7c74215e394ed8eeeb9fcc03be5))
- Update README.md ([4a08c2d](https://github.com/call518/MCP-Ambari-API/commit/4a08c2dc96f2c4802d729e9df22e65fac01f49c0))

## [2.3.1](https://github.com/call518/MCP-Ambari-API/compare/2.3.0...2.3.1) - 2025-09-17

- Update docker-compose - Add healthcheck ([1c14f89](https://github.com/call518/MCP-Ambari-API/commit/1c14f89d91fff2878f3e2e893edac5275f86b315))

## [2.3.0](https://github.com/call518/MCP-Ambari-API/compare/2.2.9...2.3.0) - 2025-09-13

- Enable host.docker.internal ([0f48ab6](https://github.com/call518/MCP-Ambari-API/commit/0f48ab6d25fea63502f9424ce2cee80c7072dcce))
- Update README.md ([cd26ae0](https://github.com/call518/MCP-Ambari-API/commit/cd26ae0456f68bd1dacbc7e0435d441971d07b11))

## [2.2.9](https://github.com/call518/MCP-Ambari-API/compare/2.2.8...2.2.9) - 2025-09-08

- Add Flow Diagram of Quickstart ([015cfb2](https://github.com/call518/MCP-Ambari-API/commit/015cfb252e4c4da59c7a2388e4047561e51151c2))

## [2.2.8](https://github.com/call518/MCP-Ambari-API/compare/2.2.7...2.2.8) - 2025-09-08

- ci(deps): bump actions/setup-python from 5 to 6 ([b8ceb4f](https://github.com/call518/MCP-Ambari-API/commit/b8ceb4f7425281091b847e89cf5fd851474e341a))

## [2.2.7](https://github.com/call518/MCP-Ambari-API/compare/2.2.6...2.2.7) - 2025-09-07

- Refactor - Update environment variable documentation and improve script error handling in multiple files ([7a67936](https://github.com/call518/MCP-Ambari-API/commit/7a67936c173fd792554a0da9859044781ceeb6ab))

## [2.2.6](https://github.com/call518/MCP-Ambari-API/compare/2.2.5...2.2.6) - 2025-09-07

- Refactor - Improve script clarity and structure in run-mcp-inspector-local.sh and run-mcp-inspector-pypi.sh; update import statement in \_\_main\_\_.py ([fd0f3cb](https://github.com/call518/MCP-Ambari-API/commit/fd0f3cb2260e7b5c20397d764960bdc1ed926fc3))

## [2.2.5](https://github.com/call518/MCP-Ambari-API/compare/2.2.4...2.2.5) - 2025-09-07

- Refactor - Update module reference in README.md and mcp-config.json.stdio for improved clarity and consistency. ([89fbdfc](https://github.com/call518/MCP-Ambari-API/commit/89fbdfcae5949d0eb0bb3d311d474ddf96e7ea50))

## [2.2.4](https://github.com/call518/MCP-Ambari-API/compare/2.2.3...2.2.4) - 2025-09-07

- Refactor - Remove unnecessary environment variables from mcp-server in docker-compose.yml and update MCP Inspector command in run-mcp-inspector-local.sh ([3a6f85a](https://github.com/call518/MCP-Ambari-API/commit/3a6f85a5811980f4781349f46fa8ab1964f52601))

## [2.2.3](https://github.com/call518/MCP-Ambari-API/compare/2.2.2...2.2.3) - 2025-09-06

- Refactor - Update entry point for MCP Ambari API and streamline server startup script ([4f781a3](https://github.com/call518/MCP-Ambari-API/commit/4f781a346e415cca07a1d6d629db7beac6e4130d))
- Add logging for REMOTE\_AUTH\_ENABLE in mcp-server-docker-cmd.sh Generated by Copilot ([4ee09da](https://github.com/call518/MCP-Ambari-API/commit/4ee09da836ba51e2641663f96766769417642f97))

## [2.2.2](https://github.com/call518/MCP-Ambari-API/compare/2.2.1...2.2.2) - 2025-09-06

- Fix - Auth Working by REMOTE\_AUTH\_ENABLE={true|flase} ([52a46f7](https://github.com/call518/MCP-Ambari-API/commit/52a46f78876d10827ce62f582948bf67d04869f2))

## [2.2.1](https://github.com/call518/MCP-Ambari-API/compare/2.2.0...2.2.1) - 2025-09-06

- Fix - List up Tools Enhance Ambari API request handling with improved error responses and timeout settings. Generated by Copilot. Affected files: functions.py, mcp\_main.py. Summary: Added timeout configuration for requests, improved error handling for empty responses, and refactored authentication setup. ([dd0a6f0](https://github.com/call518/MCP-Ambari-API/commit/dd0a6f07b33a4aabb7daf3b807aed9f0c9a74d92))

## [2.2.0](https://github.com/call518/MCP-Ambari-API/compare/2.1.2...2.2.0) - 2025-09-06

- Add Feature - Bearer Auth Token to MCP-Server ([341ade8](https://github.com/call518/MCP-Ambari-API/commit/341ade892975b34ebefb2889f20e1827abef4648))

## [2.1.2](https://github.com/call518/MCP-Ambari-API/compare/2.1.1...2.1.2) - 2025-09-06

- Remove Bearer Token Authorization ([75f192a](https://github.com/call518/MCP-Ambari-API/commit/75f192a8f40a5f73095da1622bef46b41e389dbe))

## [2.1.1](https://github.com/call518/MCP-Ambari-API/compare/2.1.0...2.1.1) - 2025-09-06

- Rename ambari\_api.py to mcp\_main.py ([56c9915](https://github.com/call518/MCP-Ambari-API/commit/56c9915c987f78e4a20ea3b504cd0454576cf215))

## [2.1.0](https://github.com/call518/MCP-Ambari-API/compare/2.0.8...2.1.0) - 2025-09-06

- Add remote authentication support for streamable-http mode in Ambari API. Generated by Copilot. Affected files: .env.example, README.md, ambari\_api.py. Introduced REMOTE\_AUTH\_ENABLE and REMOTE\_SECRET\_KEY variables, updated documentation, and implemented middleware for token validation. ([d3cb2e3](https://github.com/call518/MCP-Ambari-API/commit/d3cb2e30591c88272e66c0478326f968ea28d5b9))

## [2.0.8](https://github.com/call518/MCP-Ambari-API/compare/2.0.7...2.0.8) - 2025-09-05

- Remove Smithery.ai files ([f278fd0](https://github.com/call518/MCP-Ambari-API/commit/f278fd07ac8825df4558b5e0ba1bfc82f6dadf4b))
- Switch startCommand type from http to stdio in smithery.yaml. Generated by Copilot. ([71fe3ee](https://github.com/call518/MCP-Ambari-API/commit/71fe3ee448b19431a99cb1ec71867709e3ac112b))

## [2.0.7](https://github.com/call518/MCP-Ambari-API/compare/2.0.6...2.0.7) - 2025-09-05

- Update Ambari connection settings in configuration files and documentation. Affected files: .env.example, README.md, mcp-config.json.stdio. ([59f5a35](https://github.com/call518/MCP-Ambari-API/commit/59f5a350633378503e959f8b0cab6298dc1a8c2b))

## [2.0.6](https://github.com/call518/MCP-Ambari-API/compare/2.0.5...2.0.6) - 2025-09-05

- Refactor logging configuration to use MCP\_LOG\_LEVEL instead of AMBARI\_LOG\_LEVEL across multiple files. Affected files: .env.example, README.md, docker-compose.yml, mcp-config.json.stdio, run-mcp-inspector-pypi.sh, smithery.yaml, ambari\_api.py. ([aa4e6a9](https://github.com/call518/MCP-Ambari-API/commit/aa4e6a96d98810c7f15333ee41c5be902ee51be7))

## [2.0.5](https://github.com/call518/MCP-Ambari-API/compare/2.0.4...2.0.5) - 2025-09-04

- Remove unused Docker image version variables from README and .env.example; update image tags in docker-compose.yml. Affected files: README.md, .env.example, docker-compose.yml. Generated by Copilot. ([ae195c9](https://github.com/call518/MCP-Ambari-API/commit/ae195c92bedaf5a430498b957996e0ffe1a26666))

## [2.0.4](https://github.com/call518/MCP-Ambari-API/compare/2.0.3...2.0.4) - 2025-09-04

- Update FASTMCP\_PORT to 8000 in configuration files and documentation ([4edfb55](https://github.com/call518/MCP-Ambari-API/commit/4edfb55eb04e039e5310eb80e9742c7f7db97a0b))
- Reset Smithery.ai Deploy ([348c43e](https://github.com/call518/MCP-Ambari-API/commit/348c43e0e2157bee7aa3ab43f6a75b485433f3d8))
- Update CMD in Dockerfile to include arguments ([ca9a157](https://github.com/call518/MCP-Ambari-API/commit/ca9a1578116bf398edc704f6e83d5d6f20fc2606))
- Update Smithery configuration with required fields ([53173ee](https://github.com/call518/MCP-Ambari-API/commit/53173eecfb69eecaeaac939e252f2567bce48cee))
- Update CMD instruction in Dockerfile ([72c6bfe](https://github.com/call518/MCP-Ambari-API/commit/72c6bfeb6d770e66d48b55f1a0c0c0285b46e3ca))
- Change start command type and add commandFunction ([7f3d682](https://github.com/call518/MCP-Ambari-API/commit/7f3d682339822b99010478a1d0aa76ce6da9c63d))
- Update smithery.yaml ([8f8d1df](https://github.com/call518/MCP-Ambari-API/commit/8f8d1df205ccda7a03b0f4f6f82ed8d9cc727bf4))
- Update Dockerfile ([4425ecb](https://github.com/call518/MCP-Ambari-API/commit/4425ecb4c31d1e37c3680cc6972832e81e78f649))
- Update smithery.yaml ([dff8e06](https://github.com/call518/MCP-Ambari-API/commit/dff8e069bfb1c56167044cdbe4bba1ed127a948b))
- Update README ([c0ea1e2](https://github.com/call518/MCP-Ambari-API/commit/c0ea1e2820050991ef4b16188fb5254f6e8d13e9))
- Add Smithery configuration ([f0059ad](https://github.com/call518/MCP-Ambari-API/commit/f0059adcbe504103381781eeb92c4d91cacc1bd6))
- Add Dockerfile ([9f87b41](https://github.com/call518/MCP-Ambari-API/commit/9f87b41a39cd835bf66c39f7eeef749d66f44eb9))
- Update smithery.yaml ([99c4251](https://github.com/call518/MCP-Ambari-API/commit/99c425175881f7b68fdb15f323509fd4e3e35bda))
- Update CMD in Dockerfile to use 'stdio' ([36251ba](https://github.com/call518/MCP-Ambari-API/commit/36251bab0c8837adad7b44eba93fb656e1c5fa8a))
- Update runtime configuration and enable command function ([cf99bfc](https://github.com/call518/MCP-Ambari-API/commit/cf99bfcb46f6484935602e1df5d7297755eb07c1))
- Update Dockerfile.smithery.ai ([45f998b](https://github.com/call518/MCP-Ambari-API/commit/45f998b815482697798ced54aa8ff21e61ab3172))
- Update Dockerfile.smithery.ai ([563675c](https://github.com/call518/MCP-Ambari-API/commit/563675c7a22ce9b998b92384893e77db3d44a860))
- Fix CMD command syntax in Dockerfile ([b47e2db](https://github.com/call518/MCP-Ambari-API/commit/b47e2dba223a23f17798ab28188f80ecb1c19703))
- Update Dockerfile.smithery.ai ([53d2fa4](https://github.com/call518/MCP-Ambari-API/commit/53d2fa4486c8372c287038e82fbb7cc3a299654c))
- Modify Dockerfile to adjust CMD and EXPOSE ([86d919f](https://github.com/call518/MCP-Ambari-API/commit/86d919f9aa47d64cc2f7a15b14afc310edd8d189))
- Update Dockerfile.smithery.ai ([0d03bfe](https://github.com/call518/MCP-Ambari-API/commit/0d03bfedd172d79e00e94b0aa363bb76b9987ade))
- Update Dockerfile.smithery.ai ([2070819](https://github.com/call518/MCP-Ambari-API/commit/2070819f4d16c4757c51983334460cb8041a0dc6))
- Update Dockerfile.smithery.ai ([da1f5eb](https://github.com/call518/MCP-Ambari-API/commit/da1f5eb825a57f5e9e415ae2bbf299bdf5af7cee))
- Update Dockerfile.smithery.ai ([30f8fe7](https://github.com/call518/MCP-Ambari-API/commit/30f8fe71e14b6aad933f0e11b8197788e7c3acca))
- Delete scripts/mcp-server-docker-cmd.smithery.sh ([d3cbf22](https://github.com/call518/MCP-Ambari-API/commit/d3cbf225cfa4309f2a49a7979eca4d61bf089df2))
- Update Dockerfile.smithery.ai ([4cb3721](https://github.com/call518/MCP-Ambari-API/commit/4cb3721ac5794e15fdecc674e3e2de7b079b46cc))
- Update Dockerfile.smithery.ai ([5e47d28](https://github.com/call518/MCP-Ambari-API/commit/5e47d283760ed19a5ad8cc252c77b7c8939daef0))
- Change MCP server command type to 'stdio' ([8d930aa](https://github.com/call518/MCP-Ambari-API/commit/8d930aaa4e4c734d46ad74023e5e7144d5bf2397))
- Clean up MCP server startup script ([c72cefc](https://github.com/call518/MCP-Ambari-API/commit/c72cefcdb17ec13ba18518204b5a179ca76a4194))
- Change CMD to use mcp-server-docker-cmd.smithery.sh ([275a44b](https://github.com/call518/MCP-Ambari-API/commit/275a44bc814a5dc27850f1f27e8c419b26df201e))
- Create mcp-server-docker-cmd.smithery.sh ([2312274](https://github.com/call518/MCP-Ambari-API/commit/2312274bb1175ede1227a848fa81d58a18db206e))
- Delete .env.smithery ([9e639fe](https://github.com/call518/MCP-Ambari-API/commit/9e639fecde389639639900ca7f3b375a511472ed))
- Change FASTMCP\_PORT from 8080 to 8000 ([f9df1fc](https://github.com/call518/MCP-Ambari-API/commit/f9df1fc84ed87405722d28225911d826cdeb0e44))
- Update Dockerfile to include .env and change port ([9c24d1d](https://github.com/call518/MCP-Ambari-API/commit/9c24d1d1d53c4ce8fb6021c213260356e1eca3e6))
- Create .env.smithery ([c39e473](https://github.com/call518/MCP-Ambari-API/commit/c39e4731edef0a27d73210ea36e1a5421accde53))
- Remove Google Analytics setting ([de72a70](https://github.com/call518/MCP-Ambari-API/commit/de72a70cdffd3fa79dd0785361a55eee718344d7))
- Add Google Analytics tracking code ([4f6bb87](https://github.com/call518/MCP-Ambari-API/commit/4f6bb87b4f3d6958462ba7e099ef30d8e2091f63))
- Delete \_includes directory ([9732261](https://github.com/call518/MCP-Ambari-API/commit/9732261fc4a1f2fc1a81dc287bd37f37e45c45bc))
- Update Google Analytics and add plugins configuration ([dfa3900](https://github.com/call518/MCP-Ambari-API/commit/dfa3900c6b3fac9c398333fed1bfe2f34f67a35d))
- Add Google Analytics tracking code ([d4214e0](https://github.com/call518/MCP-Ambari-API/commit/d4214e042234a3b9e716695e1c18347c1e16a15e))
- Update \_config.yml ([e9bb965](https://github.com/call518/MCP-Ambari-API/commit/e9bb965ec1247a4c1c1f4859d3b5ba8e7088d701))
- Update \_config.yml ([ef83281](https://github.com/call518/MCP-Ambari-API/commit/ef83281ef7b021c52b20f3e40701d47d1d19d0e1))
- Delete \_includes directory ([875caca](https://github.com/call518/MCP-Ambari-API/commit/875cacad9b77951dcdfb6606da966dfa3e56df64))
- Refactor google\_analytics configuration structure ([e3d9a69](https://github.com/call518/MCP-Ambari-API/commit/e3d9a694f6fb6e9a9de83abb8e2e74d998dd44a6))
- Add Google Analytics tracking script ([eb0cce3](https://github.com/call518/MCP-Ambari-API/commit/eb0cce36f8f2d5b03736d7676acb92c7bd663944))
- Add Google Analytics tracking ID to config ([927e2d7](https://github.com/call518/MCP-Ambari-API/commit/927e2d7cfc78ad12f844dec6a3345df73b50e70b))
- Delete index.md ([409875d](https://github.com/call518/MCP-Ambari-API/commit/409875db95c8b2e50c2951ac1168fe85feaa9529))
- Delete \_layouts directory ([0e1d041](https://github.com/call518/MCP-Ambari-API/commit/0e1d041999b4975d8e696c39d1ba61ea289bae74))
- Create index.md ([c50f9d1](https://github.com/call518/MCP-Ambari-API/commit/c50f9d191c9d27ec3ef0db5e3187349445942b77))
- Revise Google Analytics script in default layout ([a0721e9](https://github.com/call518/MCP-Ambari-API/commit/a0721e92a44fde7388ca9034228b422298f9bb57))
- Remove Google Analytics section from README ([360ae56](https://github.com/call518/MCP-Ambari-API/commit/360ae560418a48d8cd080f12df1fa180559b004c))
- Add Google-Analytics ([ce47073](https://github.com/call518/MCP-Ambari-API/commit/ce47073acb3d1e75c4e0f17dc01e8975e8ce4c4e))
- Delete \_config.yml ([74a708d](https://github.com/call518/MCP-Ambari-API/commit/74a708da813f8007896126d03ed98d1f3494851e))
- Delete \_includes directory ([889a22e](https://github.com/call518/MCP-Ambari-API/commit/889a22eb065bf6b8b5cf7146db4a0b172a6dd665))
- Add Google Analytics tracking code ([4d25a53](https://github.com/call518/MCP-Ambari-API/commit/4d25a531e365cb5de6af91503c6a356a1ae4bf7d))
- Update Google Analytics configuration format ([66345ea](https://github.com/call518/MCP-Ambari-API/commit/66345ea7d4680c2487ec4402252fd3a950b57edb))
- Add \_config.yml for Github Pages ([aee3255](https://github.com/call518/MCP-Ambari-API/commit/aee3255b8b2df535a8dc0853a3336ff8950c8af3))
- Add \_config.yml for Github Pages ([653b09d](https://github.com/call518/MCP-Ambari-API/commit/653b09d5f27f5ad7b733871ade969e598f2ff6e2))
- Update Dependabot configuration for improved scheduling and organization ([4244356](https://github.com/call518/MCP-Ambari-API/commit/4244356012a3766c7767c168fc13545c13cebd7f))
- Remove stargazers and forkers badges from README.md for improved clarity. ([4e446b9](https://github.com/call518/MCP-Ambari-API/commit/4e446b9fdb0afd1c346c2f01d796b0f444807f9f))
- Reorder badges in README.md for improved visibility and clarity. ([315c5a1](https://github.com/call518/MCP-Ambari-API/commit/315c5a1e36a678d5bdf92c6d6e9ca2a800db66a4))
- Add stargazers and forkers badges to README.md for enhanced visibility. ([761586c](https://github.com/call518/MCP-Ambari-API/commit/761586c400d44d2d502eb424550a5275a7a001fc))
- Update badge order in README.md for improved visibility. ([4cfcc6e](https://github.com/call518/MCP-Ambari-API/commit/4cfcc6eeaae8d59d56761ad3baed19e166c2a50b))

## [2.0.3](https://github.com/call518/MCP-Ambari-API/compare/2.0.2...2.0.3) - 2025-08-24

- Update Ambari cluster configuration in README.md for improved clarity and accuracy. ([babecd8](https://github.com/call518/MCP-Ambari-API/commit/babecd814155d5c08093185ab2f9bf7f68815213))
- Add configuration example for multiple Ambari clusters in README.md. Generated by Copilot. ([c31b58d](https://github.com/call518/MCP-Ambari-API/commit/c31b58d70a4ba81d3830560c2a4025344e294314))

## [2.0.2](https://github.com/call518/MCP-Ambari-API/compare/2.0.1...2.0.2) - 2025-08-24

- Update REAMDE.md ([92e21f0](https://github.com/call518/MCP-Ambari-API/commit/92e21f04a8f83a741bf2fe9e19d898b2db9cdb26))
- Update REAMDE.md ([28e43c1](https://github.com/call518/MCP-Ambari-API/commit/28e43c1ec271d63fb9197f1ff181e3ee311ece40))
- Update README.md ([ff4ab6a](https://github.com/call518/MCP-Ambari-API/commit/ff4ab6a3a610fc1c4e0395686b396e7112a5bb54))
- Update README.md to add BuyMeACoffee badge for donations. Generated by Copilot. ([642722c](https://github.com/call518/MCP-Ambari-API/commit/642722c3d3868b73a9d96badb9b9d6d19f239efb))
- Update README.md ([a882441](https://github.com/call518/MCP-Ambari-API/commit/a88244177b604ec9946685cb60b541d459d8fc8d))
- Update README.md ([aba619a](https://github.com/call518/MCP-Ambari-API/commit/aba619abf718a3c3e017284aa79bb2271067b350))

## [2.0.1](https://github.com/call518/MCP-Ambari-API/compare/2.0.0...2.0.1) - 2025-08-23

- Add helper function to check active service requests and enhance service start/stop feedback in ambari\_api.py ([ef0ac07](https://github.com/call518/MCP-Ambari-API/commit/ef0ac071ad4549ee7723bba9f2eb7e920298b1b4))

## [2.0.0](https://github.com/call518/MCP-Ambari-API/compare/1.1.6...2.0.0) - 2025-08-23

- \[UPDATE\] 메인 설정파일 .env 하나로 모든 설정을 통합하는 방식으로 개선. ([5a414cd](https://github.com/call518/MCP-Ambari-API/commit/5a414cd6970f26afb07f6d64cfe64098264c0568))
- Update README.md for Contributing ([895cfec](https://github.com/call518/MCP-Ambari-API/commit/895cfecfca3df37cc1c85fca47887600fa391dfd))
- Add .github/copilot-instructions.md ([f0b7e04](https://github.com/call518/MCP-Ambari-API/commit/f0b7e04b27d593c328ae4a9f57721b04dd0f8e18))
- Delete mcp-config.json ([6e96808](https://github.com/call518/MCP-Ambari-API/commit/6e9680849c303f0a29f1eb262e6da94c1479f7b3))
- Update docker-compose.yml - restart: unless-stopped ([620add6](https://github.com/call518/MCP-Ambari-API/commit/620add6cd3c84035b256d109509f938cc0fc17d1))

## [1.1.6](https://github.com/call518/MCP-Ambari-API/compare/1.1.5...1.1.6) - 2025-08-19

- Update prompt\_template.md ([33e5095](https://github.com/call518/MCP-Ambari-API/commit/33e50957e1a793f6075dd2f7af261bbc4f2c6b64))
- Update README.md ([8e8da4d](https://github.com/call518/MCP-Ambari-API/commit/8e8da4ddff907014a0d26ccdad23f7ed3302b6d5))
- Update README.md ([0cfb3df](https://github.com/call518/MCP-Ambari-API/commit/0cfb3df3e86acd75ccbd3800a4d15e00f76e7f16))
- Update README.md ([57c5208](https://github.com/call518/MCP-Ambari-API/commit/57c5208bf1f0c03768b7d1f39eff033ad2f658a1))
- Update README.md ([325d117](https://github.com/call518/MCP-Ambari-API/commit/325d11732e0d6806a7eb0b3ad3845ef6d7657ad3))
- Update README.md ([38a80b3](https://github.com/call518/MCP-Ambari-API/commit/38a80b3a4763da0c3322cb15c6b07670777411b8))
- Update README.md ([493b1a4](https://github.com/call518/MCP-Ambari-API/commit/493b1a466199dba8eda78de743f7adce3414ae2f))
- Update README.md ([deb301f](https://github.com/call518/MCP-Ambari-API/commit/deb301fe064a0b09fab4f7ce10ae554d343df320))
- Update/FIX README.md ([080d73b](https://github.com/call518/MCP-Ambari-API/commit/080d73b35064b3f38d4cc46090d3ce25ae188a0d))
- Update README.md ([e885472](https://github.com/call518/MCP-Ambari-API/commit/e88547250f2ac2ba0468af068337f070c7533489))
- Update README.md ([42dc574](https://github.com/call518/MCP-Ambari-API/commit/42dc57499bdfa127f8786f307792f65cd1a4cf70))
- Update How to create venv for python 3.11 in README.md ([722c071](https://github.com/call518/MCP-Ambari-API/commit/722c07195f628a60229ba4187b25e412f8e8cbd3))
- Add How to create venv for python 3.11 in README.md ([0dd8aa3](https://github.com/call518/MCP-Ambari-API/commit/0dd8aa33027661612cddf31d44b09bcdd027209f))

## [1.1.5](https://github.com/call518/MCP-Ambari-API/compare/1.1.4...1.1.5) - 2025-08-18

- Update uv.lock ([f6639e6](https://github.com/call518/MCP-Ambari-API/commit/f6639e641419c06a7b7dfe2917d62adfc809c67b))
- UPDATE - Clarify Python version requirement in README.md to specify usage with virtual environment. Generated by Copilot. ([448613e](https://github.com/call518/MCP-Ambari-API/commit/448613e9c403829def695ffb0374a7d81229a6a1))
- UPDATE - Change required Python version from 3.11+ to 3.11 in README.md. Generated by Copilot. ([a9736ea](https://github.com/call518/MCP-Ambari-API/commit/a9736eaee05bcbccd9a110da2c74abfdf6ef3c55))

## [1.1.4](https://github.com/call518/MCP-Ambari-API/compare/1.1.3...1.1.4) - 2025-08-18

- UPDATE - Remove unnecessary dependencies 'requests' and 'uvicorn' from pyproject.toml. Generated by Copilot. ([d85c237](https://github.com/call518/MCP-Ambari-API/commit/d85c237ebfb8499a08e0ae849ae87643240a44dc))

## [1.1.3](https://github.com/call518/MCP-Ambari-API/compare/1.1.2...1.1.3) - 2025-08-18

- Revert "UPDATE - Change required Python version from 3.11 to 3.10 in pyproject.toml. Generated by Copilot." ([5aed692](https://github.com/call518/MCP-Ambari-API/commit/5aed6925a339e49d7c4038e8037b363cd356efb8))

## [1.1.2](https://github.com/call518/MCP-Ambari-API/compare/1.1.1...1.1.2) - 2025-08-18

- UPDATE - Change required Python version from 3.11 to 3.10 in pyproject.toml. Generated by Copilot. ([4d05d6f](https://github.com/call518/MCP-Ambari-API/commit/4d05d6fca076242831290bd3803631f772094e6e))

## [1.1.1](https://github.com/call518/MCP-Ambari-API/compare/1.1.0...1.1.1) - 2025-08-18

- UPDATE - Enhance MCP server configuration with CLI argument support for transport type, host, and port settings; add logging level determination from CLI or environment variables. Generated by Copilot. ([5c068d2](https://github.com/call518/MCP-Ambari-API/commit/5c068d2d690e7a0a6c2135cf3d4c58ef0052ab12))

## [1.1.0](https://github.com/call518/MCP-Ambari-API/compare/1.0.9...1.1.0) - 2025-08-18

- UPDATE - Reintroduce run scripts for local and PyPI inspector with environment variable configurations. Generated by Copilot. ([dfedaea](https://github.com/call518/MCP-Ambari-API/commit/dfedaea7023b2d5512d4c1f231546358c8459325))

## [1.0.9](https://github.com/call518/MCP-Ambari-API/compare/1.0.8...1.0.9) - 2025-08-18

- UPDATE - Comment out git tag fetching and version updating in Dockerfile.smithery.ai for clarity. Generated by Copilot. ([a8d4532](https://github.com/call518/MCP-Ambari-API/commit/a8d453224e0ccf9461e767b1449c530643fa3e03))
- DELETE - Remove obsolete Dockerfile and configuration files for mcp-ambari-api. Generated by Copilot. ([63ee14c](https://github.com/call518/MCP-Ambari-API/commit/63ee14c057f2da55a666c90f11a7eef9068a6e1f))

## [1.0.8](https://github.com/call518/MCP-Ambari-API/compare/1.0.7...1.0.8) - 2025-08-18

- UPDATE - Refactor mcp-server configuration and enhance command-line arguments for transport type and host/port settings. Generated by Copilot. ([ff9134e](https://github.com/call518/MCP-Ambari-API/commit/ff9134ec7bcb5b005f8b0b6398134f2a5dc88faf))

## [1.0.7](https://github.com/call518/MCP-Ambari-API/compare/1.0.6...1.0.7) - 2025-08-18

- UPDATE - Enhance warning comment in port mapping for mcp-server in docker-compose.yml for clarity. Generated by Copilot. ([8c76746](https://github.com/call518/MCP-Ambari-API/commit/8c767468671af8c5caa28c49f1d02dd9a0cdd818))
- UPDATE - Change FASTMCP\_PORT from 18000 to 18001 for consistency across configurations. Generated by Copilot. ([cea3039](https://github.com/call518/MCP-Ambari-API/commit/cea3039b45a3a802907391879a85481767a3b02d))
- UPDATE - Correct CMD syntax in Dockerfile.MCP-Server for consistency. Generated by Copilot. ([bd4869a](https://github.com/call518/MCP-Ambari-API/commit/bd4869a00cc7ba6f0609df4f1a6141630a7eeae6))

## [1.0.6](https://github.com/call518/MCP-Ambari-API/compare/1.0.5...1.0.6) - 2025-08-18

- UPDATE - Correct warning comment in port mapping for mcp-server in docker-compose.yml for accuracy. Generated by Copilot. ([dc8dd40](https://github.com/call518/MCP-Ambari-API/commit/dc8dd40a1476530b08338e9ac296c0febe12b8b0))
- UPDATE - Add warning comment to port mapping in docker-compose.yml for clarity. Generated by Copilot. ([3e045c0](https://github.com/call518/MCP-Ambari-API/commit/3e045c06789921e04d9d4109365d7a341dec5b08))

## [1.0.5](https://github.com/call518/MCP-Ambari-API/compare/1.0.4...1.0.5) - 2025-08-18

- UPDATE - Refactor environment variable usage from MCP\_SERVER\_PORT to FASTMCP\_PORT for improved clarity and consistency in README.md, docker-compose.yml, mcp-server-docker-cmd.sh, and ambari\_api.py. Generated by Copilot. ([08ae5b5](https://github.com/call518/MCP-Ambari-API/commit/08ae5b5335d5c352ba3fd0d6025b8cea6921387a))
- UPDATE - Refactor environment variable definitions in Dockerfile.smithery.ai for consistency and clarity. Generated by Copilot. ([2538f0b](https://github.com/call518/MCP-Ambari-API/commit/2538f0b57d26a37c3c49b01dd422048ea1f5a16d))
- UPDATE - Refactor HTTP server initialization to use FASTMCP\_HOST and MCP\_SERVER\_PORT for improved clarity and consistency. Generated by Copilot. ([ffd9bfd](https://github.com/call518/MCP-Ambari-API/commit/ffd9bfd97d74ed43af7ea9049867e024404d335f))
- UPDATE - Simplify MCP\_SERVER\_PORT environment variable definition in Dockerfile and adjust usage in ambari\_api.py for consistency. Generated by Copilot. ([25983a2](https://github.com/call518/MCP-Ambari-API/commit/25983a230a36fcdcc378aa8d930fbd312a4e3b66))
- UPDATE - Refactor environment variable definitions in Dockerfile.smithery.ai for clarity. Generated by Copilot. ([aaf6119](https://github.com/call518/MCP-Ambari-API/commit/aaf61195d3c46fde42e706dd5974914670ccff37))
- UPDATE - Change default FASTMCP\_HOST value to '0.0.0.0' in Dockerfile and ambari\_api.py for consistency. Generated by Copilot. ([c9b5646](https://github.com/call518/MCP-Ambari-API/commit/c9b56469166a26d46cec8eddeb0f9a0b8e878ca3))
- UPDATE - Enclose FASTMCP\_HOST value in quotes for consistency in Dockerfile.smithery.ai. Generated by Copilot. ([9c2fc2f](https://github.com/call518/MCP-Ambari-API/commit/9c2fc2fcdb9f2c0ab940e30c8a88a95d2b32bd16))
- BUGFIX - 'MCP\_SERVER\_PORT' Env and Add 'FASTMCP\_HOST 'Env for Smithery.ai ([2da20d9](https://github.com/call518/MCP-Ambari-API/commit/2da20d91fb1eafc29271a22430c7b2500e4f2df8))
- ADD - Create glama.json file with initial schema and maintainers list. Generated by Copilot. ([4484f97](https://github.com/call518/MCP-Ambari-API/commit/4484f971d38c5d32c20085241776a36d91d446ec))
- Bump actions/checkout from 4 to 5 ([27d9efc](https://github.com/call518/MCP-Ambari-API/commit/27d9efc09138a28ee759700f0b70f15575799440))
- UPDATE/FIX - Revise README.md for enhanced clarity and structure. Generated by Copilot. ([67f9941](https://github.com/call518/MCP-Ambari-API/commit/67f9941288782f68ca3cf186aa3a0a679a8cc11f))
- UPDATE/FIX - Adjust formatting of benefits section in README.md for improved clarity. Generated by Copilot. ([fe7d498](https://github.com/call518/MCP-Ambari-API/commit/fe7d4981e8be4147c8448fa2a7cafa27dd38e52d))
- UPDATE/FIX - Revise README.md for clarity and formatting improvements. Generated by Copilot. ([ca9b499](https://github.com/call518/MCP-Ambari-API/commit/ca9b499b684ba74b9d6a11bf08eb8b313765d00d))

## [1.0.4](https://github.com/call518/MCP-Ambari-API/compare/1.0.3...1.0.4) - 2025-08-17

- UPDATE/FIX - Correct transport mode notation in README.md for Local MCP configuration. Generated by Copilot. ([4dc16e8](https://github.com/call518/MCP-Ambari-API/commit/4dc16e864381c58bb890bc8c37b3341cdf4cbb71))
- UPDATE/FIX - Correct transport mode reference from 'http' to 'streamable-http' in README.md. Generated by Copilot. ([aa75295](https://github.com/call518/MCP-Ambari-API/commit/aa752959a45307b7687618e9c9d64716f0e52fd0))
- UPDATE/FIX - Correct transport mode references from 'streamable-http' to 'http' in ambari\_api.py and README.md. Generated by Copilot. ([5ea72b7](https://github.com/call518/MCP-Ambari-API/commit/5ea72b78129d492794fa2e59c26a3edecd9da5f6))
- UPDATE/FIX - Update comment to reflect 'streamable-http' as default transport when MCP\_SERVER\_PORT is set in ambari\_api.py. Generated by Copilot. ([4609066](https://github.com/call518/MCP-Ambari-API/commit/4609066caea4130bdad817c87060f9b3454e5a37))
- UPDATE/FIX - Correct transport mode references from 'http' to 'streamable-http' in README.md and ambari\_api.py. Generated by Copilot. ([9ab34c5](https://github.com/call518/MCP-Ambari-API/commit/9ab34c51a5854f3aed1b95b38c242808db2b3584))

## [1.0.3](https://github.com/call518/MCP-Ambari-API/compare/1.0.2...1.0.3) - 2025-08-17

- UPDATE/FIX - Enable 'streamable-http' transport for MCP server in ambari\_api.py. Generated by Copilot. ([73d418a](https://github.com/call518/MCP-Ambari-API/commit/73d418a9a22e87c2256e165e5fe29e9245f6b6d8))
- Refactor README.md for improved clarity and organization. Generated by Copilot. ([043ea89](https://github.com/call518/MCP-Ambari-API/commit/043ea8969b08102f2a73fbcd44a9debe75eef5f8))
- Remove 'reviewers' field from dependabot configuration in dependabot.yml. Generated by Copilot. ([659cee1](https://github.com/call518/MCP-Ambari-API/commit/659cee10b1ef74bf26845fff5707fa61c427d254))

## [1.0.2](https://github.com/call518/MCP-Ambari-API/compare/1.0.1...1.0.2) - 2025-08-16

- UPDATE/FIX - Replcae 'streamable-http' with 'http' (Disable 'streamable-http') ([823589f](https://github.com/call518/MCP-Ambari-API/commit/823589f4d69ae778a24f25d9e13e91da292646c3))

## [1.0.1](https://github.com/call518/MCP-Ambari-API/compare/1.0.0...1.0.1) - 2025-08-16

- Update README.md to clarify transport modes and enhance usage instructions. Generated by Copilot. ([82f1192](https://github.com/call518/MCP-Ambari-API/commit/82f1192b874f2e93a7e32237f5e3874fff631d89))

## [1.0.0](https://github.com/call518/MCP-Ambari-API/compare/0.6.0...1.0.0) - 2025-08-16

- \<Update\> Support 'stdio' + 'streamable-http' and Refactor Docker-Compose  Env. ([9f8b373](https://github.com/call518/MCP-Ambari-API/commit/9f8b373fcdbedb8da0f162cea324a23dc10244bd))
- Update Dockerfile to include additional packages in the installation step. Generated by Copilot. ([c539505](https://github.com/call518/MCP-Ambari-API/commit/c53950572214c07c76def2f212177ae43e39608b))

## [0.6.0](https://github.com/call518/MCP-Ambari-API/compare/0.5.9...0.6.0) - 2025-08-16

- Update MCP Proxy Server image version to 1.0.1 in docker-compose.yml. Generated by Copilot. ([b04eb67](https://github.com/call518/MCP-Ambari-API/commit/b04eb67365337ccad6e2365001ad1d470d8b680b))

## [0.5.9](https://github.com/call518/MCP-Ambari-API/compare/0.5.8...0.5.9) - 2025-08-16

- Update transport options in main function for mcp.run() calls to use port 18000. Generated by Copilot. ([3ec3512](https://github.com/call518/MCP-Ambari-API/commit/3ec351277db744fe5e73a04225b6673411606845))

## [0.5.8](https://github.com/call518/MCP-Ambari-API/compare/0.5.7...0.5.8) - 2025-08-16

- Update CMD in Dockerfile to include --hot-reload and bump version in build script to 1.0.1. Generated by Copilot. ([b17ba33](https://github.com/call518/MCP-Ambari-API/commit/b17ba33029e2b4d9d48e892e172b9ef1abc0b2c0))

## [0.5.7](https://github.com/call518/MCP-Ambari-API/compare/0.5.6...0.5.7) - 2025-08-16

- Update transport options in main function for mcp.run() calls. Generated by Copilot. ([3be6a1f](https://github.com/call518/MCP-Ambari-API/commit/3be6a1f0e8c711090fd2e8ae69df3057cfbfe621))

## [0.5.6](https://github.com/call518/MCP-Ambari-API/compare/0.5.5...0.5.6) - 2025-08-16

- Remove Smithery.ai ([e16bace](https://github.com/call518/MCP-Ambari-API/commit/e16bace6c63abe8f444664335fc06bfadf10f0ad))

## [0.5.5](https://github.com/call518/MCP-Ambari-API/compare/0.5.4...0.5.5) - 2025-08-16

- Add transport='http' and transport="streamable-http" ([cf771fe](https://github.com/call518/MCP-Ambari-API/commit/cf771fe92e127d476fa7c3ac4607ae63d2601c4f))

## [0.5.4](https://github.com/call518/MCP-Ambari-API/compare/0.5.3...0.5.4) - 2025-08-16

- Remove CI workflow, delete test cases, and clean up dependencies in configuration files. Generated by Copilot. ([dcd9166](https://github.com/call518/MCP-Ambari-API/commit/dcd9166779eaa4569d0a1a0c34b6bfee30dec0c9))
- Remove curl command for fetching registry from Dockerfile.smithery.ai. Generated by Copilot. ([e39e5bf](https://github.com/call518/MCP-Ambari-API/commit/e39e5bfee11642c986c8c4da179f4007675a886c))
- Add curl command to fetch registry in Dockerfile.smithery.ai. Generated by Copilot. ([41e84e2](https://github.com/call518/MCP-Ambari-API/commit/41e84e2dfcc884c611ea926313b480d3b6461e2d))
- Add pip install for wheel upgrade in Dockerfile.smithery.ai. Generated by Copilot. ([ddc227a](https://github.com/call518/MCP-Ambari-API/commit/ddc227abdff09a6d5ea865dfcd08a83072986486))
- Update Dockerfile.smithery.ai to use --no-cache-dir option for pip install. Generated by Copilot. ([8d6dafd](https://github.com/call518/MCP-Ambari-API/commit/8d6dafdaf59179ccceea66acc8e4873a751b870f))
- Refactor Dockerfile.smithery.ai: Remove waiting mechanism and streamline dependency installation. Generated by Copilot. ([4321c85](https://github.com/call518/MCP-Ambari-API/commit/4321c855c0fee703536c6625dc8a6978ff3fb60b))

## [0.5.3](https://github.com/call518/MCP-Ambari-API/compare/0.5.2...0.5.3) - 2025-08-15

- Remove test profile configuration from smithery.yaml. Generated by Copilot. ([8ec3a2e](https://github.com/call518/MCP-Ambari-API/commit/8ec3a2ecc5e976415174dc60a90efa3858e3e6b9))
- Reinstate waiting mechanism in Dockerfile for pypi.org build completion. Generated by Copilot. ([68858d1](https://github.com/call518/MCP-Ambari-API/commit/68858d1f45f8d73daa9482f43aadd31c225e73c5))

## [0.5.2](https://github.com/call518/MCP-Ambari-API/compare/0.5.1...0.5.2) - 2025-08-15

- Update Dockerfile and smithery.yaml to modify dependency versions and add test profile configuration. Generated by Copilot. ([1c5c3f2](https://github.com/call518/MCP-Ambari-API/commit/1c5c3f218553c0b3f717e4f5540bc35538bb6218))
- Update dependencies in pyproject.toml and uv.lock to latest versions. Generated by Copilot. ([0a87314](https://github.com/call518/MCP-Ambari-API/commit/0a873149111514451ea76d7c4530f641e179f6ed))
- Remove unused code and comments from Dockerfile.smithery.ai. Generated by Copilot. ([8b13aae](https://github.com/call518/MCP-Ambari-API/commit/8b13aae9ceac613268df0b88520f7b358b6cec5c))

## [0.5.1](https://github.com/call518/MCP-Ambari-API/compare/0.5.0...0.5.1) - 2025-08-15

- Fix version number in pyproject.toml from 0.1.0 to 0.0.0. Generated by Copilot. ([88d6f8d](https://github.com/call518/MCP-Ambari-API/commit/88d6f8dbb99b80f5cb52836439bc6eca987afdbc))

## [0.5.0](https://github.com/call518/MCP-Ambari-API/compare/0.4.9...0.5.0) - 2025-08-15

- Update README.md to add example query section and enhance usage examples. Generated by Copilot. ([c973224](https://github.com/call518/MCP-Ambari-API/commit/c9732244544aa772b6b0b74ea1f0c71901849948))
- Update README.md to enhance usage instructions and configuration details for MCP Tools environment setup. Generated by Copilot. ([49acab0](https://github.com/call518/MCP-Ambari-API/commit/49acab05eba587991059c90d1d6de122e4d3ca48))

## [0.4.9](https://github.com/call518/MCP-Ambari-API/compare/0.4.8...0.4.9) - 2025-08-14

- Implement code changes to enhance functionality and improve performance ([0cd0d91](https://github.com/call518/MCP-Ambari-API/commit/0cd0d91ce9fec4a68b5cb1770f981f05c60eb094))
- Update port mappings in docker-compose.yml for open-webui and mcpo-proxy services. Generated by Copilot. ([3655215](https://github.com/call518/MCP-Ambari-API/commit/3655215531b95bf9d12817420708874f886cc47f))
- Add verification badge to README.md for enhanced project credibility. Generated by Copilot. ([3b578bf](https://github.com/call518/MCP-Ambari-API/commit/3b578bfe130ed5328b7289c8be837c4e5172fbfd))
- Add MSeeP.ai badge to README.md ([c10c3ac](https://github.com/call518/MCP-Ambari-API/commit/c10c3accb82bec0b2280fb8f5356ee7ef8a73d4f))

## [0.4.8](https://github.com/call518/MCP-Ambari-API/compare/0.4.7...0.4.8) - 2025-08-14

- Update README and prompt template to clarify read-only mode and guidelines for API usage; includes mandatory data retrieval instructions. Generated by Copilot. ([4595c12](https://github.com/call518/MCP-Ambari-API/commit/4595c126f02fb0b6945672450d5a0803132258d2))

## [0.4.7](https://github.com/call518/MCP-Ambari-API/compare/0.4.6...0.4.7) - 2025-08-14

- Bugfix datetime range of 'get\_alerts\_history' Update README and prompt template for clarity; refactor timestamp handling in functions. Generated by Copilot. ([5703661](https://github.com/call518/MCP-Ambari-API/commit/5703661b2ec979ad59c1c17eb0cfcb6fcaffe38b))
- Add time context support to get\_alerts\_history for improved natural language processing; includes detailed instructions for LLM calculations. Generated by Copilot. ([c094c01](https://github.com/call518/MCP-Ambari-API/commit/c094c01a3ea1d506a1ec0f36c6f7ded8551ad771))
- Add get\_current\_time\_context tool for accurate date calculations and update prompt template for date verification; includes detailed usage examples. Generated by Copilot. ([f3a4b46](https://github.com/call518/MCP-Ambari-API/commit/f3a4b46a15241168dfa2236375068ca843aa79fe))
- Add alert formatting utility functions for improved alert management ([2f2b3d2](https://github.com/call518/MCP-Ambari-API/commit/2f2b3d23645f0e9bf42c26afbc174acd99ad1813))
- Add alert management tools and update documentation for get\_alert\_history and get\_current\_alerts; includes detailed filtering options. Generated by Copilot. ([3356b01](https://github.com/call518/MCP-Ambari-API/commit/3356b01cbecc7b1ddc03b3ce196cc59d8792b6af))
- Add get\_alert\_history and get\_current\_alerts tools for retrieving alert data from Ambari cluster; includes detailed documentation and filtering options. Generated by Copilot. ([e6f1a68](https://github.com/call518/MCP-Ambari-API/commit/e6f1a68a0721280c74cc925c10e2b9626e661a19))

## [0.4.6](https://github.com/call518/MCP-Ambari-API/compare/0.4.5...0.4.6) - 2025-08-14

- Refactor CI workflow and update dependencies for improved testing setup; includes verification step for pytest version. Generated by Copilot. ([2eba244](https://github.com/call518/MCP-Ambari-API/commit/2eba244000565f6333cc617e0340113fd95d3544))

## [0.4.5](https://github.com/call518/MCP-Ambari-API/compare/0.4.4...0.4.5) - 2025-08-14

- Add CI workflow configuration for automated testing and linting; includes setup for Python versions 3.11 and 3.12. Generated by Copilot. ([05d0566](https://github.com/call518/MCP-Ambari-API/commit/05d05667bd47ee2ffcc2fd77a9a68eb298d89d3a))
- Remove user management implementation and tests; update README to include user management features. Generated by Copilot. ([6ca64ee](https://github.com/call518/MCP-Ambari-API/commit/6ca64eeec5cbf78b37c5c4299060cc1637fd4d25))
- Add user management tools: list\_users and get\_user functions with tests and documentation. Generated by Copilot. ([780c08e](https://github.com/call518/MCP-Ambari-API/commit/780c08e7d13c7728e67318697c8c5634ee7640e5))

## [0.4.4](https://github.com/call518/MCP-Ambari-API/compare/0.4.3...0.4.4) - 2025-08-13

- Add title to dump\_configurations tool in ambari\_api.py for clarity. Generated by Copilot. ([09d8937](https://github.com/call518/MCP-Ambari-API/commit/09d8937a62350e49bd1bf6a4ed3c3c53698777b7))
- Update .gitignore to include additional patterns for Visual Studio Code and Copilot instructions. Generated by Copilot. ([00bb21f](https://github.com/call518/MCP-Ambari-API/commit/00bb21fd4ffd6d380010e592206f2e7144191eae))
- Update .gitignore to include patterns for pytest cache and pycache directories. Generated by Copilot. ([42bb730](https://github.com/call518/MCP-Ambari-API/commit/42bb7307f9854dc5abaaa2e1a1721ca3e17f1b7f))

## [0.4.3](https://github.com/call518/MCP-Ambari-API/compare/0.4.2...0.4.3) - 2025-08-13

- Update README and ambari\_api.py to include link to Ambari API documents. Generated by Copilot. ([8b46bef](https://github.com/call518/MCP-Ambari-API/commit/8b46bef4702690884c03bf41754f52fbc83f7d47))
- Refactor waiting mechanism in Dockerfile to ensure UUID retrieval before countdown. Generated by Copilot. ([0b08ec5](https://github.com/call518/MCP-Ambari-API/commit/0b08ec55b8d471b5e32730b2fea9b7b6a9c03556))

## [0.4.2](https://github.com/call518/MCP-Ambari-API/compare/0.4.1...0.4.2) - 2025-08-12

- Enhance waiting mechanism in Dockerfile to display countdown during startup. Generated by Copilot. ([29d9ab1](https://github.com/call518/MCP-Ambari-API/commit/29d9ab1df1af4218ae6a1067cc20f5956f98d0c4))
- Update dependencies for Publish to PyPI job in pypi-publish.yml. Generated by Copilot. ([9dcb17d](https://github.com/call518/MCP-Ambari-API/commit/9dcb17d922a255f6ba321a64d8b088ef68353efc))
- Update dependencies for Publish to PyPI job in pypi-publish.yml. Generated by Copilot. ([92d95d0](https://github.com/call518/MCP-Ambari-API/commit/92d95d0c539e9edc05025519093c0f54dbc98762))
- Remove the make-git-tag-latest.sh script. Generated by Copilot. Affected file: make-git-tag-latest.sh. This change eliminates the script responsible for creating and pushing timestamped git tags. ([cf503a6](https://github.com/call518/MCP-Ambari-API/commit/cf503a65ab7db7400e9177b573713141d0978421))
- Add script to create and push a new git tag based on current date and time. Generated by Copilot. Affected file: make-git-tag-latest.sh. This script automates the tagging process by generating a timestamped tag and pushing it to the remote repository. ([c0fd996](https://github.com/call518/MCP-Ambari-API/commit/c0fd996ed4768da14a63f02fe0c4eff5757fdfc1))

## [0.4.1](https://github.com/call518/MCP-Ambari-API/compare/0.4.0...0.4.1) - 2025-08-12

- Refactor logging decorator in functions.py for improved error handling and performance. Generated by Copilot. Affected file: functions.py. This change enhances the log\_tool decorator to include timing and result categorization for better logging insights. ([2294b52](https://github.com/call518/MCP-Ambari-API/commit/2294b529acc33a93cb23678a131f95d782ca934a))

## [0.4.0](https://github.com/call518/MCP-Ambari-API/compare/0.3.9...0.4.0) - 2025-08-12

- Reduce sleep duration in Dockerfile.smithery.ai from 300 to 120 seconds. Generated by Copilot. Affected file: Dockerfile.smithery.ai. This change optimizes the build process by decreasing the initial sleep time. ([9be50f1](https://github.com/call518/MCP-Ambari-API/commit/9be50f1e3706f99ce4713d95726f8f6eaced056a))

## [0.3.9](https://github.com/call518/MCP-Ambari-API/compare/0.3.8...0.3.9) - 2025-08-12

- Refactor Dockerfile for smithery.ai: remove unnecessary directory creation and copy commands. Generated by Copilot. Affected file: Dockerfile.smithery.ai. This update simplifies the Dockerfile by eliminating the creation of the /app/config directory and the associated copy command. ([03a585d](https://github.com/call518/MCP-Ambari-API/commit/03a585d813aa4980a20c32214e9e75586d34ffbc))

## [0.3.8](https://github.com/call518/MCP-Ambari-API/compare/0.3.7...0.3.8) - 2025-08-12

- Remove obsolete Dockerfiles and add new Dockerfile for OpenWebUI-MCPO-Proxy and smithery.ai. Generated by Copilot. Affected files: Dockerfile, Dockerfile.for-OpenWebUI-MCPO-Proxy, Dockerfile.OpenWebUI-MCPO-Proxy, Dockerfile.smithery.ai, smithery.yaml. This update consolidates Dockerfile management and improves build configurations. ([bedc26b](https://github.com/call518/MCP-Ambari-API/commit/bedc26b56f7baca8e73f3588eff248ecb15d6e2b))

## [0.3.7](https://github.com/call518/MCP-Ambari-API/compare/0.3.6...0.3.7) - 2025-08-12

- Update pip install command in Dockerfile to use --upgrade for dependencies. Generated by Copilot. Affected file: Dockerfile. ([505b44e](https://github.com/call518/MCP-Ambari-API/commit/505b44e78c47742159e99f2e68693306e0adeb05))
- Add 'set -euo pipefail' to improve error handling in run scripts. Generated by Copilot. Affected files: run-mcp-inspector-local.sh, run-mcp-inspector-pypi.sh. ([388b0f5](https://github.com/call518/MCP-Ambari-API/commit/388b0f5418b6f8d2f5a729978d0c3f35e99549e7))
- Update error handling in build script to use 'set -euo pipefail' for improved robustness. Generated by Copilot. Affected file: build-mcpo-server-docker-image.sh. ([1123cd1](https://github.com/call518/MCP-Ambari-API/commit/1123cd101e27eb7f830105843ff82e87df8b44ae))

## [0.3.6](https://github.com/call518/MCP-Ambari-API/compare/0.3.5...0.3.6) - 2025-08-11

- Update README ([4c5bd3b](https://github.com/call518/MCP-Ambari-API/commit/4c5bd3b5425ed2772ddf98eebb4588527b9c17ae))

## [0.3.5](https://github.com/call518/MCP-Ambari-API/compare/0.3.4...0.3.5) - 2025-08-11

- Update secret status for Ambari configuration parameters in smithery.yaml. Generated by Copilot. Affected file: smithery.yaml. Changed AMBARI\_HOST, AMBARI\_PORT, AMBARI\_USER, AMBARI\_PASS, AMBARI\_CLUSTER\_NAME, and AMBARI\_LOG\_LEVEL from secret: true to secret: false to improve accessibility. ([140729b](https://github.com/call518/MCP-Ambari-API/commit/140729b25804c5c69882375ab426c309bb26d48d))

## [0.3.4](https://github.com/call518/MCP-Ambari-API/compare/0.3.3...0.3.4) - 2025-08-11

- Update log level handling in configuration files and scripts. Generated by Copilot. Affected files: mcp-config.json.local, mcp-config.json.pypi, run-mcp-inspector-local.sh, run-mcp-inspector-pypi.sh. Removed log level argument from command args and ensured log level is set in environment variables. ([de4c0b4](https://github.com/call518/MCP-Ambari-API/commit/de4c0b46ff4bd3eba242464a606c8553da217168))
- Add run-mcp-inspector-local.sh script for local development setup. Generated by Copilot. ([1f8ac3d](https://github.com/call518/MCP-Ambari-API/commit/1f8ac3de536ac55c29920bbfadcfd3583aee4f4c))
- Add run-mcp-inspector-pypi.sh script for executing inspector with Pypi package. Generated by Copilot. ([9f539e0](https://github.com/call518/MCP-Ambari-API/commit/9f539e0521a60777311c725a6d5319d5aa172e69))
- Change file permissions for ambari\_api.py to improve security. Generated by Copilot. ([f85333e](https://github.com/call518/MCP-Ambari-API/commit/f85333ecd1831fab3d5f3a15ea09cbb40c73cb4a))

## [0.3.3](https://github.com/call518/MCP-Ambari-API/compare/0.3.2...0.3.3) - 2025-08-11

- Update Dockerfile path and image name for mcpo-proxy in build script and docker-compose. Generated by Copilot. ([c37e9a1](https://github.com/call518/MCP-Ambari-API/commit/c37e9a14af634c844a2aa7aa7f9a861364dca36f))

## [0.3.2](https://github.com/call518/MCP-Ambari-API/compare/0.3.1...0.3.2) - 2025-08-11

- Fix typos in configuration files and update volume name in docker-compose.yml. Generated by Copilot. ([a9fa1df](https://github.com/call518/MCP-Ambari-API/commit/a9fa1df5c36dd0b4003a59ceed67e5714be1ebd4))

## [0.3.1](https://github.com/call518/MCP-Ambari-API/compare/0.3.0...0.3.1) - 2025-08-11

- Remove obsolete Dockerfile.for-OpenWebUI and update docker-compose.yml for consistent container naming. Generated by Copilot. ([891b197](https://github.com/call518/MCP-Ambari-API/commit/891b197acf4a3b75bc0f9b5a131145cbc6dd4dae))

## [0.3.0](https://github.com/call518/MCP-Ambari-API/compare/0.2.9...0.3.0) - 2025-08-11

- Remove obsolete Dockerfile.for-OpenWebUI.bak to streamline project structure. Generated by Copilot. ([46a10b6](https://github.com/call518/MCP-Ambari-API/commit/46a10b6ef35faffda6c09c9266c0ae9475765ca0))
- Add AMBARI\_LOG\_LEVEL configuration to README.md for enhanced logging setup. Generated by Copilot. ([0e4ec6b](https://github.com/call518/MCP-Ambari-API/commit/0e4ec6b54e6816f7e6ad35f406f007e534cfcef1))
- Add AMBARI\_LOG\_LEVEL configuration to mcp-config files for improved logging. Generated by Copilot. ([33662ab](https://github.com/call518/MCP-Ambari-API/commit/33662ab817f1793b68a6c73df90575821cdcb423))
- Add local demo tip for MCP configuration setup in README.md. Generated by Copilot. ([5acb203](https://github.com/call518/MCP-Ambari-API/commit/5acb2034ef8a3b7d9adc5822a645b4a4e712cbc2))
- Remove mcp-config.json as it is no longer needed. Generated by Copilot. ([bc91fa7](https://github.com/call518/MCP-Ambari-API/commit/bc91fa750ef0193ab9487e065ed1d10ed15e07c6))
- Add mcp-config.json to .gitignore for better file management. Generated by Copilot. ([dfdab3f](https://github.com/call518/MCP-Ambari-API/commit/dfdab3f551b16413d283feee6ecf9cecded69f5d))

## [0.2.9](https://github.com/call518/MCP-Ambari-API/compare/0.2.8...0.2.9) - 2025-08-11

- Add package data configuration for prompt\_template.md in pyproject.toml. Generated by Copilot. ([1932303](https://github.com/call518/MCP-Ambari-API/commit/1932303bd5cdcf0f3fee3b8a079beb73d7a4b838))
- Update .gitignore to move .pytest\_cache entry for better organization. Generated by Copilot. ([17982a5](https://github.com/call518/MCP-Ambari-API/commit/17982a58fc14f9c6cc9a62153aed66cd261e25b6))

## [0.2.8](https://github.com/call518/MCP-Ambari-API/compare/0.2.7...0.2.8) - 2025-08-10

- Enhance logging capabilities by adding log level configuration to Ambari API and related files. Generated by Copilot. - Affected files: README.md, mcp-config.json, mcp-config.json.local, mcp-config.json.pypi, smithery.yaml, ambari\_api.py - Summary: Introduced structured logging with adjustable log levels via environment variables and CLI flags, ensuring better observability and debugging. ([5433b90](https://github.com/call518/MCP-Ambari-API/commit/5433b90b991aa11e4fc5ec1944d66040c26ae8f7))
- Add logging decorator for tool functions and enhance request logging in Ambari API. Generated by Copilot. ([c174cf3](https://github.com/call518/MCP-Ambari-API/commit/c174cf34823abdbf94cce025736157248ad3b1a4))
- Remove ambari\_api\_new.py file to streamline the codebase. Generated by Copilot. ([c608588](https://github.com/call518/MCP-Ambari-API/commit/c60858852f6e0b80bc3bbb9e8e9ae1c73029315a))

## [0.2.7](https://github.com/call518/MCP-Ambari-API/compare/0.2.6...0.2.7) - 2025-08-10

- Refactor Smithery configuration to use uppercase environment variable names for consistency. Generated by Copilot. ([0606b9f](https://github.com/call518/MCP-Ambari-API/commit/0606b9f3b2bb0b6a473db327260bb18246f828f6))
- Update default ambariHost value to 127.0.0.1 in Smithery configuration for consistency. Generated by Copilot. ([3418084](https://github.com/call518/MCP-Ambari-API/commit/3418084ef252a23a8f1fc2b9042609759b7272d3))
- Update default ambariHost value to host.docker.internal in Smithery configuration for consistency. Generated by Copilot. ([657b70b](https://github.com/call518/MCP-Ambari-API/commit/657b70bb51853680bd5c8c27bedfe2ef81adaa9d))
- Update default ambariHost value to 127.0.0.1 in Smithery configuration for consistency. Generated by Copilot. ([403b91a](https://github.com/call518/MCP-Ambari-API/commit/403b91a570f9275e013e29e148067a363e208b5b))

## [0.2.6](https://github.com/call518/MCP-Ambari-API/compare/0.2.5...0.2.6) - 2025-08-09

- Mark ambariPort, ambariUser, ambariPass, and ambariClusterName as secret in Smithery configuration for enhanced security. Generated by Copilot. ([40e7f61](https://github.com/call518/MCP-Ambari-API/commit/40e7f619fd18e9f2e8429daec48bc71d2c3b862d))

## [0.2.5](https://github.com/call518/MCP-Ambari-API/compare/0.2.4...0.2.5) - 2025-08-09

- Mark ambariHost as secret in Smithery configuration for enhanced security. Generated by Copilot. ([a34e270](https://github.com/call518/MCP-Ambari-API/commit/a34e270178bed1b4ea3bc9e0aa481669db72665f))
- Add smithery badge to README for enhanced visibility. Generated by Copilot. ([9b562cd](https://github.com/call518/MCP-Ambari-API/commit/9b562cd1514ce38e310d010c58ecf7b7a6d624d5))

## [0.2.4](https://github.com/call518/MCP-Ambari-API/compare/0.2.3...0.2.4) - 2025-08-09

- Add Smithery.ai Link and Intro and Screenshot ([4aaad88](https://github.com/call518/MCP-Ambari-API/commit/4aaad88b0c929fb3d8826367edb6ac7a428dfe92))
- Remove packageVersion from Smithery configuration for MCP Ambari API. Generated by Copilot. ([7c8fa1f](https://github.com/call518/MCP-Ambari-API/commit/7c8fa1f5d2f9f9f3ae04624a18aa1f1bd6b39b25))
- Update for smithery.ai ([b6d0929](https://github.com/call518/MCP-Ambari-API/commit/b6d0929d83bed019481c7a4247c6fdee3f339e9c))

## [0.2.3](https://github.com/call518/MCP-Ambari-API/compare/0.2.2...0.2.3) - 2025-08-09

- Remove CHANGELOG.md and update prompt template for clarity on component status retrieval. Generated by Copilot. ([1374b6d](https://github.com/call518/MCP-Ambari-API/commit/1374b6d69ca799d40f24c70e7fd5f40cf9670e7e))
- Fix: Improve host component state retrieval ([c202c97](https://github.com/call518/MCP-Ambari-API/commit/c202c9786e5ad226608266b23cbcb61dcbeb1f78))
- Refactor docker-compose and configuration files for improved structure and clarity. Generated by Copilot. - Updated volume mappings in docker-compose.yml - Changed command and args for ambar-api in mcp-config.json and mcp-config.json.local - Added PYTHONPATH environment variable - Updated uv.lock with new package dependencies ([71e2e90](https://github.com/call518/MCP-Ambari-API/commit/71e2e90672e8e1b3608445e1b8b3404a3cd33949))
- Update command and arguments for ambar-api in mcp-config.json and mcp-config.json.local. Generated by Copilot. ([b119cb3](https://github.com/call518/MCP-Ambari-API/commit/b119cb3191687967cd2c9eed6c09419d870c7707))
- Add run-mcp-inspector.sh script for executing the inspector with specified environment variables. Generated by Copilot. ([cfcd3fb](https://github.com/call518/MCP-Ambari-API/commit/cfcd3fbcf082fa1313872aa806050f995bb10973))

## [0.2.2](https://github.com/call518/MCP-Ambari-API/compare/0.2.1...0.2.2) - 2025-08-09

- Refactor code structure for improved readability and maintainability ([352ef61](https://github.com/call518/MCP-Ambari-API/commit/352ef610d8718483dc2d4441f8306c5310fb1cc2))
- Refactor version injection and configuration replacement in PyPI publish workflow. Generated by Copilot. ([86a3c16](https://github.com/call518/MCP-Ambari-API/commit/86a3c165f5bb57c23eae38783a71690964f66e3c))

## [0.2.1](https://github.com/call518/MCP-Ambari-API/compare/0.2.0...0.2.1) - 2025-08-09

- Refactor prompt template tests to verify content instead of version metadata. Generated by Copilot. ([3f797f5](https://github.com/call518/MCP-Ambari-API/commit/3f797f5d7b7afbf3c3028ca14042ee574752a7dd))
- Update service restart functions to include request IDs in responses and enhance prompt template with ID handling instructions. Generated by Copilot. ([af8cfd8](https://github.com/call518/MCP-Ambari-API/commit/af8cfd83bbd86600dcd01a3bd17628f2a1f5aaba))
- Increase sleep duration in service restart functions for improved stability. Generated by Copilot. ([99617f2](https://github.com/call518/MCP-Ambari-API/commit/99617f2c6e7e70a8496f761d1c4796b6a9f5ff9e))
- Add mcp-config.json.local and mcp-config.json.pypi with updated server configurations for ambari-api. Generated by Copilot. ([e682b14](https://github.com/call518/MCP-Ambari-API/commit/e682b14b7c8d9260cab64ed3dfc0155a34f7cc12))

## [0.2.0](https://github.com/call518/MCP-Ambari-API/compare/0.1.9...0.2.0) - 2025-08-09

- Refactor prompt\_template\_section to reuse multi-line format for headings and add test for help format consistency. Generated by Copilot. ([6df9b5b](https://github.com/call518/MCP-Ambari-API/commit/6df9b5ba2c487917f51fc3fe508747a28a700fff))

## [0.1.9](https://github.com/call518/MCP-Ambari-API/compare/0.1.8...0.1.9) - 2025-08-09

- Update mcp-config.json to change command and args for ambari-api server. Generated by Copilot. ([a887133](https://github.com/call518/MCP-Ambari-API/commit/a887133bcbe89b7364be51e3ceaced6276602354))

## [0.1.8](https://github.com/call518/MCP-Ambari-API/compare/0.1.7...0.1.8) - 2025-08-09

- Enhance prompt template functions with improved heading extraction and usage instructions. Generated by Copilot. ([c8ea754](https://github.com/call518/MCP-Ambari-API/commit/c8ea7542367744e8569c47ebc268b9150c77e67d))

## [0.1.7](https://github.com/call518/MCP-Ambari-API/compare/0.1.6...0.1.7) - 2025-08-09

- Enhance prompt template functions with detailed usage instructions and error handling ([76d599f](https://github.com/call518/MCP-Ambari-API/commit/76d599f891708533b0bd79d798ef2b9fe1d10003))

## [0.1.6](https://github.com/call518/MCP-Ambari-API/compare/0.1.5...0.1.6) - 2025-08-09

- Add MCP prompt template functionality for enhanced discoverability ([9c5559f](https://github.com/call518/MCP-Ambari-API/commit/9c5559fa2b7685be6c77fbde27def773749e6785))

## [0.1.5](https://github.com/call518/MCP-Ambari-API/compare/0.1.4...0.1.5) - 2025-08-09

- Enhance MCP Ambari API with prompt template functionality and tests ([7e69bc9](https://github.com/call518/MCP-Ambari-API/commit/7e69bc9dacb65f0744e5ca31b901826afb4b9acc))
- Update README.md to clarify Ambari-3.0 Cluster setup instructions and remove redundant link Generated by Copilot Related issue: #123 Related PR: #456 Affected files: README.md Summary: Revised the Ambari-3.0 Cluster section to streamline instructions and improve clarity. ([00a1da8](https://github.com/call518/MCP-Ambari-API/commit/00a1da8c74c203e355d583b5653ae5532264e95c))
- Update README.md to rename Ambari-3.0 Cluster deployment link for clarity ([9dc5587](https://github.com/call518/MCP-Ambari-API/commit/9dc55879566a1cbbd9c62a53e0386586c2e28d0a))
- Update README.md to clarify Ambari-3.0 Cluster deployment instructions Generated by Copilot Related issue: #123 Related PR: #456 Affected files: README.md Summary: Modified the wording in the Tested Env. section to enhance clarity regarding the deployment of the Ambari-3.0 Cluster. ([2ee8f7b](https://github.com/call518/MCP-Ambari-API/commit/2ee8f7b83da25d041b7a95756e8cd1cc7c487f17))
- Update README.md to include tested environment details and setup instructions for Ambari cluster ([b351d36](https://github.com/call518/MCP-Ambari-API/commit/b351d360d6c159b4324a2ac866c3dbbcb4f67420))

## [0.1.4](https://github.com/call518/MCP-Ambari-API/compare/0.1.3...0.1.4) - 2025-08-07

- functions.py 만들고 유틸리티 함수 이동 및 list\_hosts(), get\_host\_details() 추가, 그리고 README.md 내용 반영. ([114743a](https://github.com/call518/MCP-Ambari-API/commit/114743aa6965d282b7b2ce83b6e54765d52e7109))
- Update : functions.py 추가 및 유틸리티 함수 이동 및 README.md 반영. ([c6ac3a8](https://github.com/call518/MCP-Ambari-API/commit/c6ac3a8e688a93b3f60d0e56cd60e8b8c7cb62af))

## [0.1.3](https://github.com/call518/MCP-Ambari-API/compare/0.1.2...0.1.3) - 2025-08-07

- Add detailed asynchronous host information retrieval and formatting ([7b1dac1](https://github.com/call518/MCP-Ambari-API/commit/7b1dac12c3207f467add461328d064ad3037747a))
- Enhance host details retrieval in Ambari API ([ac50f5e](https://github.com/call518/MCP-Ambari-API/commit/ac50f5e60e269125d478a3f520bd3ae40943a0f9))
- Implement code changes to enhance functionality and improve performance ([3c36c46](https://github.com/call518/MCP-Ambari-API/commit/3c36c465cb97c311cf53d25af1a9ccc73994a607))
- Refactor code structure for improved readability and maintainability ([7ed3684](https://github.com/call518/MCP-Ambari-API/commit/7ed3684701cdaeb307cd8c3df34053563dd71c1d))
- Update feature checklist in README.md to reflect current capabilities and remove outdated items. Generated by Copilot. ([512ff6d](https://github.com/call518/MCP-Ambari-API/commit/512ff6d07f763e189445e3212fdc90f3d0c9fde8))
- Refactor code structure for improved readability and maintainability ([379d24b](https://github.com/call518/MCP-Ambari-API/commit/379d24be3fe6b0cb6634e9fd12bd92771d8c869a))
- Remove redundant example query image from README.md and update documentation accordingly. Generated by Copilot. ([d01905b](https://github.com/call518/MCP-Ambari-API/commit/d01905bd4358fc4831654a3d3a2d06d820ccc7f1))
- Update example Q&A image for improved clarity in documentation ([910e580](https://github.com/call518/MCP-Ambari-API/commit/910e580cc49cabcb4bf3499a2a2fa8df0e454f17))
- Update README.md to enhance examples for querying Ambari cluster ([1cc90ba](https://github.com/call518/MCP-Ambari-API/commit/1cc90ba499c927afb4c83d6c5b0b75f175386542))
- Update Example Screenshot for Ambari MCP Query ([f77d00f](https://github.com/call518/MCP-Ambari-API/commit/f77d00f51a700b6bc36b07c196d0705d9d378f50))

## [0.1.2](https://github.com/call518/MCP-Ambari-API/compare/0.1.1...0.1.2) - 2025-08-07

- Add roadmap section to README.md outlining implemented and planned features ([827fe04](https://github.com/call518/MCP-Ambari-API/commit/827fe04ba2d63270429b7c35d2d37c9a413417de))
- Update README.md to remove question mark from "How To Use" section header for consistency ([14988b1](https://github.com/call518/MCP-Ambari-API/commit/14988b1844c4ce24255f25976ee9b55274c0cd47))
- Fix heading formatting in README.md for consistency ([f716864](https://github.com/call518/MCP-Ambari-API/commit/f716864f19361ba3a76d57c7abcc89f6d06ee09c))
- Update README.md for improved clarity and usage instructions ([dac89af](https://github.com/call518/MCP-Ambari-API/commit/dac89af9452ff40887a6ee2941e73ea6f624d550))
- Update mcpo-proxy-api-docs.png with new documentation visuals ([04c4828](https://github.com/call518/MCP-Ambari-API/commit/04c4828a4dc5eea78c07f05c014501d908369b4b))
- Refactor code structure for improved readability and maintainability ([fc42c45](https://github.com/call518/MCP-Ambari-API/commit/fc42c45e0bf6c2b18240f89695e60ec532a18e64))
- Add Dockerfile, build script, and configuration for mcpo-server and open-webui services ([9e185e4](https://github.com/call518/MCP-Ambari-API/commit/9e185e452d04125aca2afee43dc9dcd5e4e30638))

## [0.1.1](https://github.com/call518/MCP-Ambari-API/compare/0.0.4...0.1.1) - 2025-08-07


## [0.0.4](https://github.com/call518/MCP-Ambari-API/compare/0.0.3...0.0.4) - 2025-08-07

- Refactor pyproject.toml for build-system and package finding configuration ([e5605cd](https://github.com/call518/MCP-Ambari-API/commit/e5605cdf52644b064854f21556c497dfd9eea78e))

## [0.0.3](https://github.com/call518/MCP-Ambari-API/compare/0.0.2...0.0.3) - 2025-08-07

- Fix package inclusion and script entry point in pyproject.toml ([e79ee88](https://github.com/call518/MCP-Ambari-API/commit/e79ee887b2206d35afba1b280c45fd0caa768ac6))
- Implement Ambari API integration for service management ([d091e2d](https://github.com/call518/MCP-Ambari-API/commit/d091e2d8c272895914373442d70ab386c4a6a490))

## [0.0.2](https://github.com/call518/MCP-Ambari-API/commits/0.0.2) - 2025-08-07

- Bump actions/download-artifact from 4 to 5 ([a18ed4a](https://github.com/call518/MCP-Ambari-API/commit/a18ed4a1aa543ab703950a5cfe3a37f581161b86))
- Add GitHub Actions configuration for Dependabot updates ([657e515](https://github.com/call518/MCP-Ambari-API/commit/657e5156ff6ba92f3c94c7289d352dc0d75c58ff))
- Add Dependabot configuration for pip and GitHub Actions updates ([9e5ea3e](https://github.com/call518/MCP-Ambari-API/commit/9e5ea3e7b03e607c054e6295f678e9624b67c81b))
- Update version in pyproject.toml to 0.0.0 and add PyPI publish workflow Generated by Copilot ([bd97104](https://github.com/call518/MCP-Ambari-API/commit/bd97104cd980e5b2a6de2a89e16555c33917d42e))
- first commit ([056a35c](https://github.com/call518/MCP-Ambari-API/commit/056a35c412dbe54d8fc1a380888b85897893e82c))
