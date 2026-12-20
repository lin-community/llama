# llama

`llama.cpp` C API dynamic FFI bindings and idiomatic Lin wrappers for local LLM inference.

Raw bindings (`src/raw.lin`) are generated directly from the official `llama.cpp` `v1.2.0` C headers (`headers/llama.h`, MIT License, commit `7b923e6`) using `bindgen --mode dynamic` (`std.ffi` + `LoadLibraryA`/`dlopen`, zero link-time C toolchain dependency).

## Features

- **Dynamic Loading (`std.ffi`)**: Loads `llama` at runtime with cross-platform candidate resolution (`llama.dll` / `libllama.so` / `libllama.dylib`) and `LIN_LLAMA_LIB` environment variable override.
- **Model & Context Lifecycle**: `Model`, `Context`, `SamplerChain`, and `Batch` provide idempotent `Release()` methods designed for Lin's `defer`, plus structured option validation (`ModelOptions`, `ContextOptions`, `SamplerOptions`, `GenerateOptions`).
- **Tokenizer (`Vocab`)**: Automatic two-pass buffer sizing for `Tokenize`, `TokenToPiece`, and `Detokenize`, plus special token queries (`BosToken`, `EosToken`, `IsEog`, `IsControl`).
- **Sampler Chain (`SamplerChain`)**: Supports greedy, top-K, top-P, min-P, temperature, distribution RNG, and repetition/frequency/presence penalties.
- **Batch Decoding & Text Generation**: Wraps `llama_batch_ext_*` and `llama_process` (`Decode` / `Encode`), plus a high-level `Context.Generate` prefill + autoregressive loop.

## Upstream Headers

- Source: [`ggml-org/llama.cpp`](https://github.com/ggml-org/llama.cpp) tag `v1.2.0` (`7b923e6`)
- Files: `headers/llama.h` and its included GGML headers (`ggml.h`, `ggml-alloc.h`, `ggml-backend.h`, `ggml-cpu.h`, `ggml-opt.h`, `gguf.h`)
- Upstream License: MIT

## Regenerating Raw Bindings

`src/raw.lin` is generated from `headers/llama.h` with [`bindgen`](https://github.com/lin-community/bindgen):

```bash
bindgen --mode dynamic \
  --input headers/llama.h \
  --output src/raw.lin \
  --lib llama \
  --libs libllama.so,libllama.dylib \
  --env LIN_LLAMA_LIB \
  --allow-prefix llama_,LLAMA_ \
  --rename keep
```

## Quick Example

```lin
import llama

fun Main() -> Unit ! llama.LlamaError {
	if !llama.IsAvailable() {
		return .Ok(.())
	}

	try llama.BackendInit()
	defer { _ = llama.BackendFree() }

	let model = try llama.Model.LoadFromFile("model.gguf")
	defer model.Release()

	let vocab = try model.GetVocab()
	let ctx = try model.CreateContext(llama.ContextOptions.Default())
	defer ctx.Release()

	let sampler = try llama.SamplerChain.FromOptions(
		llama.SamplerOptions.Default(),
		vocab.NTokens(),
	)
	defer sampler.Release()

	let output = try ctx.Generate(vocab, sampler, "Hello, world!", llama.GenerateOptions.Default())
	Println(output)
	.Ok(.())
}
```

## Environment Variables

- `LIN_LLAMA_LIB`: Optional explicit path to the `llama` shared library (`llama.dll` / `libllama.so` / `libllama.dylib`).

## Development & Testing

All unit tests run cleanly even without a local `llama` shared library or GGUF model:

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
```

## License

Apache-2.0
