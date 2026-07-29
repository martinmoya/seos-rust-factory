````markdown
# SEOS Rust Factory Plugin

A SEOS plugin that acts as your autonomous Systems Engineer. It generates modern Rust code for high-performance, memory-safe applications, and WebAssembly, writing it directly to your disk.

## 🚀 Features

- **Autonomous Execution:** Generates Rust code based on your description and writes it directly to disk. No copy-pasting required.
- **Smart File Naming:** Automatically parses the generated code to find `fn xxx`, `struct xxx`, or `impl xxx` and uses that name for the file (e.g., `parser.rs`).
- **Safe Rust Emphasis:** Instructs the LLM to use safe Rust practices, ownership concepts, and standard library features.
- **Project Structure:** Automatically creates a `rust_project/src/` directory in your active workspace.
- **Audit & Metrics:** Integrates natively with SEOS's `AuditService` and `MetricsService` to track file creation.

## 📦 Installation

Inside your SEOS console, run:

```text
/install https://github.com/martinmoya/seos-rust-factory.git
```

## 💻 Usage

Use the `/rust` command followed by a description of what you need.

### Syntax

```text
/rust <description>
```

## 📝 Examples

### 1. Generate a CLI Tool

```text
/rust A CLI tool to parse a CSV file and calculate the average of a specific column
```

**Result:** Creates `rust_project/src/csv_parser.rs`.

### 2. Generate a Data Structure

```text
/rust A struct to represent a 3D vector with methods for addition and scalar multiplication
```

**Result:** Creates `rust_project/src/vector3.rs`.

## ⚙️ How It Works

1. The agent receives your command and constructs a prompt asking for modern Rust code.
2. The LLM generates the code inside a Markdown block.
3. The agent extracts the code and uses a regular expression to find `fn`, `struct`, or `impl` definitions.
4. It saves the file in `rust_project/src/` with the `.rs` extension.
5. SEOS logs the action to the immutable audit trail.

## 🔧 Requirements

- SEOS v3.0.0 or higher.
- An active LLM provider configured in SEOS (LM Studio, Ollama, OpenAI, etc.).
