# Amazon Silk

[Front-End Web & Mobile](README.md) · [AWS Amplify](aws-amplify.md) · [AWS Device Farm](aws-device-farm.md)

Amazon Silk is a web browser for supported Amazon devices. Learn to review a web experience for a different viewport and input method, and identify the evidence that separates browser behavior from a frontend or backend problem. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [What is Amazon Silk?](https://docs.aws.amazon.com/silk/latest/developerguide/what-is-silk.html) · [Silk documentation index](https://docs.aws.amazon.com/silk/) | Read the browser model and device and developer documentation. |
| [Develop web content](https://docs.aws.amazon.com/silk/latest/developerguide/developing.html) · [Screen resolution](https://docs.aws.amazon.com/silk/latest/developerguide/screen-size.html) | Check how viewport, scaling and content design affect user actions. |
| [Build version](https://docs.aws.amazon.com/silk/latest/developerguide/version.html) · [User agent strings](https://docs.aws.amazon.com/silk/latest/developerguide/user-agent.html) | Identify the browser and version associated with a test observation. Use the documented device capabilities and feature tests when deciding what to support. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Responsive content](https://docs.aws.amazon.com/silk/latest/developerguide/screen-size.html) | Distinguish device pixels and layout viewport. Use responsive text, focus and layout checks on the supported device family. |
| [Available features and version](https://docs.aws.amazon.com/silk/latest/developerguide/developing.html) · [User agent](https://docs.aws.amazon.com/silk/latest/developerguide/user-agent.html) | Use feature detection for behavior, and record user agent and browser build as diagnostic context. Confirm behavior on the actual supported input method. |
| [Focus and keyboard accessibility](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html) | Keep actions accessible through keyboard or equivalent input. Set a visible focus order so users can return to a stable control after new content arrives. |

### Review an order-status page on a shared screen

**Design exercise** using fictional inputs.

A team wants to show a synthetic shipment status on a supported Amazon device in a review room. The page has a status heading, an Update action, and a compact history. The device may use touch or remote-style directional input according to its supported capabilities.

| Review case | Expected behavior |
| --- | --- |
| Open with narrow or distant viewing assumptions | The status text remains visible and readable without horizontal scrolling. Controls have accessible labels. |
| Move focus to Update | Focus remains visible and can reach each intended control through the supported input sequence. |
| Apply a new synthetic status | The display updates from `ACCEPTED` to `FULFILLED` while focus, position, and a clear status announcement remain usable. |
| Lose the connection | The page labels the displayed status as stale and offers a retry. The shared screen contains fixture data without private account or order details. |

A device-specific review can uncover focus and layout behavior that a desktop viewport alone misses. Maintain a small repeatable browser matrix and record the evidence alongside the version and input method. [Silk developer guidance](https://docs.aws.amazon.com/silk/latest/developerguide/developing.html) · [WCAG focus visible](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html)

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Update is visible but unreachable | Check focus order and native control semantics, then compare remote-style or keyboard input with touch. Record the browser version and device. | [Browser build version](https://docs.aws.amazon.com/silk/latest/developerguide/version.html) |
| Text clips at the reported resolution | Inspect viewport configuration, font and container sizes, and whether zoom or device mode changed. Compare the same fixture at representative layout widths. | [Screen resolution](https://docs.aws.amazon.com/silk/latest/developerguide/screen-size.html) |
| Browser shows a network or authorization error | Compare the timestamp, app environment, and a redacted observation with the API and hosting evidence. Use a local frontend fixture to isolate UI behavior. | [Develop web content](https://docs.aws.amazon.com/silk/latest/developerguide/developing.html) |

## Videos and training

Use these recordings as viewing material. Consult the current documentation for supported versions, configuration and availability.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Browsing on the Amazon Fire TV](https://www.youtube.com/watch?v=ZfsT9voErVc) | TetraLogical | 2025-06 | Accessibility-focused walkthrough of browsing on Fire TV. |
| [Como Usar Navegador e Entrar em Sites no Fire Tv Stick (Amazon Silk)](https://www.youtube.com/watch?v=Mf71C9-5Snc) | Gustavo Alves | 2024-10 | Independent Fire TV browser walkthrough for directional input and opening pages. |
| [How to Clear Browser History on Amazon Kindle Fire](https://www.youtube.com/watch?v=2DN2KCnMX1M) | EvilComp | 2023-03 | Historical browser history controls on a Fire tablet. Check the actual device for current settings and layout. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Version the frontend and test fixture along with the documented support matrix. Use local checks for viewport layout, focus order, retry behavior, and connection recovery. Record supported device and browser observations separately when a team has an authorized device-testing environment. | [Silk version guidance](https://docs.aws.amazon.com/silk/latest/developerguide/version.html) · [Keyboard accessibility](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Silk version guidance](https://docs.aws.amazon.com/silk/latest/developerguide/version.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Treat shared and personal viewing environments as separate access and retention contexts. If an app handles real order data, apply backend authorization, protected communication, and an explicit sign-out and cache policy. Use redacted or fictional screenshots when sharing browser evidence. [Amazon Silk documentation](https://docs.aws.amazon.com/silk/) · [Amplify Hosting security](https://docs.aws.amazon.com/amplify/hosting/userguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Explain why layout viewport, device pixels, and browser version are different evidence. |
| 2 | Work through the example | Trace keyboard or directional focus for the four synthetic UI states. |
| 3 | Check operational evidence | Write a useful bug report for clipped text or an unreachable control. |

## Start-here bookmarks

- [Develop web content for Silk](https://docs.aws.amazon.com/silk/latest/developerguide/developing.html) for browser behavior.
- [Screen resolution](https://docs.aws.amazon.com/silk/latest/developerguide/screen-size.html) for responsive design.
- [Determine the browser build](https://docs.aws.amazon.com/silk/latest/developerguide/version.html) for diagnostics.
