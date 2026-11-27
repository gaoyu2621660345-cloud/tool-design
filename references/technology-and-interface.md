# Technology And Interface

## Separate Technical Language From UI Language

“使用的语言”有两层含义，必须分别决定：

- **实现语言/框架**：Rust、C++、C#、Python、JavaScript/TypeScript、Qt、egui、WPF、WinUI、Tauri 等。
- **界面语言**：中文、English 或其他 locale，以及数字、单位、时间和错误提示的本地化方式。

当前 RM 底盘工具采用 Rust + egui 是既有案例，不是所有上位机的默认答案。

## Technology Selection

Choose using constraints, not fashion:

| Constraint | Strong candidate | Tradeoffs |
|---|---|---|
| Single-file cross-platform executable, custom drawing, high-rate plots | Rust + egui | Custom UI; accessibility and native control behavior need deliberate work |
| Rich native desktop controls, industrial hardware integration, cross-platform | C++/Qt/Qt Quick | Build/deployment complexity; licensing must be checked |
| Windows-only enterprise/admin tool, forms and OS integration | C# + WPF/WinUI | Platform lock-in; runtime/packaging strategy required |
| Fast lab prototype, instrument SDKs, scripting workflow | Python + PySide/Qt | Packaging, deployment and performance need care |
| Web-like UI with local desktop shell | Tauri/Electron | Bundle/runtime size, IPC security and webview compatibility |
| Remote browser access or multi-user dashboard | Local web service/browser app | Authentication, TLS, session control and network exposure |
| Production automation and repeatability | CLI/headless core | Not suitable as the only operator UI |

Decide and record:

- target operating systems;
- hardware/SDK language support;
- required plot, image, table or waveform density;
- installed runtime restrictions;
- offline/air-gapped deployment;
- code-signing and update strategy;
- accessibility and localization requirements;
- team maintenance and license constraints.

## Interface Architecture

Keep UI strings and business state separate:

```text
state/enum/error key  -> message catalog -> localized text + parameters
device value          -> formatter       -> localized label + canonical unit
command result        -> notification    -> title, reason, recovery action
```

Do not build user-facing messages by concatenating translated fragments. Use complete templates with named placeholders so word order can change.

## Multilingual UI

Support translation for:

- menus, buttons, page titles and tooltips;
- connection/readiness states and dynamic errors;
- parameter descriptions and validation messages;
- log filters and log-level names;
- upgrade phases and recovery instructions;
- table headers, units, captions and chart legends.

Rules:

- keep stable message keys separate from localized values;
- preserve IDs, file paths, command names and protocol symbols;
- include units and parameter placeholders in translation review;
- persist the selected locale or follow the OS setting intentionally;
- switch dynamic text immediately without restarting the connection;
- test long strings; English/Chinese expansion can change line wrapping;
- keep log timestamps and filenames locale-independent and sortable;
- provide a readable fallback if a translation key is missing.

For East Asian text, verify the bundled/system font has CJK coverage. For portable binaries, embed a licensed subset if the host cannot be assumed to have the font. Test mixed Latin/CJK and numeric alignment.

## Visual System

Define a small, consistent visual language before page implementation:

- title/heading/body/caption scale and line spacing;
- side margins, gutters and card/table spacing;
- primary, secondary and destructive action styles;
- connection/degraded/fault/edit/persisted status colors plus text or icons;
- form labels, help text, validation location and disabled reason;
- chart colors, legend layout, units and time-window control;
- modal priority and whether it blocks all other work.

Do not use color alone. Combine color with text, iconography and placement. Keep operational status visible even when users switch pages.

## High DPI And Screen Sizes

Test at 100%, 125%, 150% and 200% scale and at the smallest supported window size.

- prefer responsive column weights over fixed pixel panels;
- keep control hit targets and text readable;
- reserve scrollbar width so content does not jump or clip;
- prevent tables from widening the parent card indefinitely;
- wrap long error paths and logs inside their panel;
- make charts resize without growing the window or pushing adjacent cards away;
- test multi-monitor movement and font substitution.

## Input And Accessibility

- Make keyboard focus visible and provide predictable tab order.
- Support common keyboard operations where the workflow requires speed or hands-on operation.
- Expose labels for icon-only controls.
- Disabled controls should explain why they are unavailable.
- Use contrast and text, not color alone, to convey state.
- Do not depend on animation for status.
- Keep destructive actions separated from frequent actions.
- Ensure tabular numeric values remain aligned and readable.

## Interface Acceptance

Before considering the UI complete, review:

- the first screen answers “which device, connected or ready, and what can I do?”;
- every state/error has an actionable next step;
- all locale strings and dynamic errors are translated;
- layout survives the longest expected text and smallest supported window;
- charts/tables/logs do not force the page wider;
- high DPI and CJK/Latin fonts render correctly;
- safety and destructive controls are visually distinct and explain their consequences;
- keyboard/pointer-only workflows are both testable where relevant.
