<!-- .github/copilot-instructions.md - guidance for AI coding agents -->
# Copilot / AI Agent Instructions

Purpose: provide concise, actionable guidance so an AI coding agent can be immediately productive in this repository.

- **Big picture**: This repository is minimal and contains small, standalone source files rather than a full multi-module project. The only source directory is `jsman/` which currently contains a single Java source file `mastergit.java`. There is no build system (Maven/Gradle) or test harness present.

- **Key files to inspect**:
  - `jsman/mastergit.java` — primary Java source (single-file style). Example issues in this file indicate the project expects simple `javac`/`java` runs.
  - `tempCodeRunnerFile.python` — a scratch/demo Python file. Not part of a packaged app.

- **Build / run (Windows PowerShell)**: there is no CI or build tool configured; the project uses direct `javac`/`java` invocation for the Java file. Use the repository root or change into `jsman/`.

  - Compile and run (PowerShell):

    ```powershell
    cd "c:\Users\janis\Desktop\mastering-git\jsman\" ; if ($?) { javac mastergit.java } ; if ($?) { java mastergit }
    ```

  - Note: the `java` command expects a compiled `mastergit.class` and that `mastergit.java` declares `public class mastergit` with a proper `main` method.

- **Project-specific conventions & patterns**:
  - Single-file Java style: source files live in `jsman/` and are expected to be compiled directly with `javac`. There are no package statements in the current file.
  - Filenames must match the public class name (e.g., `mastergit.java` → `public class mastergit`).
  - No test framework, no dependency manifest; changes should be minimal and self-contained.

- **Common repo-specific issues & how AI should fix them**:
  - Bug example (present in `jsman/mastergit.java`): the file includes `console.log("Hello, World!");` which is JavaScript, not Java — this prevents compilation. Replace with a valid Java `main` method.

    Suggested fix pattern (apply only if intent is to make runnable Java):

    ```java
    public class mastergit {
        public static void main(String[] args) {
            System.out.println("Hello, World!");
        }
    }
    ```

  - If converting to a package-based structure, add a `package` line and update file paths and `javac` invocations accordingly. Prefer minimal edits unless the user requests a full refactor.

- **Integration points & external dependencies**:
  - None detected. There are no external libraries, build configs, or CI files in the repository root.

- **Developer workflows an AI should suggest or follow**:
  - For small edits: update the file under `jsman/`, then run the above PowerShell commands to compile and run.
  - For larger refactors (introducing packages or build tools): propose a plan, create a minimal `pom.xml` or `build.gradle` and update project layout only after user confirmation.

- **When editing code**:
  - Keep changes minimal and focused. Explain any transformation in one or two sentences in the PR description.
  - If fixing compile errors, include the failing `javac` output in the PR to make validation easy.

- **What not to change without approval**:
  - Do not reorganize the repository into modules or add a build system without asking — this repo appears intentionally minimal.

If anything is unclear or you want me to expand examples (e.g., add a `pom.xml` and sample tests), tell me which direction you'd like and I will update this file accordingly.
