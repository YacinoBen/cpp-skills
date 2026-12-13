# Code Documentation & API Reference Standards

## Overview

Guidelines for writing clear, maintainable, and automated documentation codebases using Doxygen standards, ensuring public APIs, behavioral contracts, and concurrency guarantees are explicitly specified.

## Doxygen Formatting & Tags

- **Standard Comment Blocks**: Use Doxygen-compatible comment styles (`///` for single-line/brief comments and `/** ... */` for detailed multi-line blocks) on all headers and public interfaces. Every header file, namespace, class, struct, enum, concept, and function declaration must include a formal Doxygen comment block specifying `@brief`, `@param`, `@return`, and `@throws` (or `noexcept` guarantees) where applicable.
- **Structured Metadata Tags**: Use standard Doxygen tags consistently to enable automated API reference generation (HTML/XML/Sphinx):
  - `@brief`: Concise one-line summary of the class, function, or file.
  - `@tparam` & `@param`: Document template parameters and function arguments, specifying ownership (`[in]`, `[out]`, `[in,out]`) and preconditions.
  - `@return`: Describe return values, including `std::expected` error states or `std::optional` empty semantics.
  - `@throws` / `@exception`: Explicitly list exceptions thrown or guarantee `noexcept` behavior.
  - `@note` & `@warning`: Highlight critical edge cases, lifetime constraints, or performance caveats.
- **Tag Order**: `@brief`, then `@tparam`, then `@param`, then `@return`, then `@throws`, then `@note` / `@warning`, then `@code`.
- **Conditional Tags**: Add `@tparam`, `@param`, `@return`, `@throws`, or `@note` / `@warning` only when the entity has the corresponding feature. A function without template parameters has no `@tparam`; a `void` function has no `@return`.
- **Ownership Is Mandatory**: Every `@param` carries `[in]`, `[out]`, or `[in,out]`, including `const` references (use `[in]`).
- **Empty Semantics Examples**: For `std::optional` returns, state when `std::nullopt` is returned (for example, "`std::nullopt` if `N == 0`").

## Public API & Contract Documentation

- **Thorough Public Coverage**: Every public class, struct, free function, enum, and concept in `include/` must be fully documented; keep internal implementation details in `.cpp` files concise and focused on *why* rather than *what*.
- **Inline Comments (`//`)**: Use concise `//` comments inside function bodies to explain *why* non-obvious logic, memory optimizations, or hardware/OS constraints are implemented—never state the obvious.
- **Preconditions & Postconditions**: Clearly state valid input ranges, pointer non-nullability requirements, and guaranteed object states upon completion. Every function with a precondition states it explicitly (for example, "`N > 0`" or "`ptr != nullptr`"). Postconditions describe the guaranteed state after the call (for example, "the input is not modified"). Numerical inputs that can produce NaN or infinity state whether they are accepted or rejected.
- **Usage Examples (`@code` / `@endcode`)**: Embed compilable, self-contained usage snippets directly inside class and complex function docblocks to demonstrate idiomatic usage. Trivial one-line helpers do not need an example.
- **Entry Points**: `main` is not part of the public API. It is documented with a short `@brief` and `@return` only.
- **Comment Style Consistency**: Use one comment style (`///` or `/** ... */`) consistently within a file.
- **No Paraphrasing**: A comment that repeats what the next line does must be removed.

## Thread Safety & Concurrency Contracts

- **Explicit Synchronization Guarantees**: Document the thread-safety level of every public class and function using clear, standardized terminology in its `@note`:
  - **Thread-Safe**: Safe for concurrent read and write access from multiple threads without external synchronization.
  - **Thread-Compatible**: Safe for concurrent `const` (read-only) access across threads, provided no thread mutates the instance simultaneously. Pure functions that share no state and take inputs by value or `const` reference are thread-compatible by default; state it explicitly.
  - **Thread-Hostile / Not Thread-Safe**: Requires external synchronization (e.g., `std::scoped_lock`) or thread-affine execution.
- **Locking & Ordering Requirements**: Document any internal locks acquired, callback re-entrancy rules, or potential deadlock hazards in `@warning`.

## Example Template

```cpp
/// @brief Computes the arithmetic mean of an array, starting from a custom initial value.
/// @tparam T Floating-point element type. Must satisfy `std::floating_point`.
/// @tparam N Number of elements. Must be greater than 0 for a result to exist.
/// @tparam U Type of the initial value. Must be convertible to `T`.
/// @param[in] values Array of values. Not modified.
/// @param[in] init Starting value of the accumulation.
/// @return The mean, or `std::nullopt` if `N == 0`.
/// @note Thread-compatible: the function shares no state.
/// @warning `init` is added to the sum, so the mean is shifted by `init / N`.
///          NaN or infinite `init` propagates to the result.
/// @code
/// std::array<double, 3> v{1.0, 2.0, 3.0};
/// auto m = mean(v, 0.0); // m == 2.0
/// @endcode
template <std::floating_point T, std::size_t N, typename U>
    requires std::convertible_to<U, T>
[[nodiscard]] std::optional<T> mean(const std::array<T, N>& values, U init) noexcept;
```

## Maintenance & CI/CD Enforcement

- **Synchronized Updates**: Treat documentation updates as mandatory part of code reviews. Any pull request modifying public signatures or behavior must update the corresponding Doxygen comments and `README.md` guides simultaneously.
- **Automated Documentation Builds**: Enforce warning-free Doxygen generation (`WARN_AS_ERROR = YES` in `Doxyfile`) within the CI/CD pipeline to catch broken references, undocumented parameters, and stale tags automatically.
- **Review Checklist**: A reviewer rejects a public entity whose block lacks `@brief`, ownership on a parameter, or its thread-safety level.