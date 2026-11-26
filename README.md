# cppoptions

A C++ options pricing library with a polymorphic option hierarchy and
interchangeable pricing methods (closed-form and Monte Carlo), with
finite difference methods and an interactive visualization planned.

**Status:** Active development. See [Roadmap](#roadmap) for what is
implemented and what is planned.

## Features

- Option class hierarchy: European and perpetual American calls/puts
- Closed-form pricing and Greeks (delta, gamma, ...) for [list what you actually have]
- Monte Carlo pricer built on a `PricingMethod` interface
- Parameter sweeps over price/Greeks via templated `PriceOverParam` /
  `QuantityOverParam` [work in progress!]


## Design

`Option` is an abstract root holding the shared model parameters
(S, K, sigma, r, b). `EuropeanOption` adds expiry T and the d1/d2
helpers shared by its call and put leaves. The perpetual American branch
has no intermediate class, since its calls and puts share no common helpers.

Pricing methods derive from `PricingMethod`, so an option can be priced
by different engines without changing the option classes.


## Build

Requirements: C++[17/20] compiler, CMake [version], Boost [version].

    git clone https://github.com/jasonliu7324/cppoptions
    cd cppoptions
    cmake -S . -B build
    cmake --build build
    ./build/[executable name]


## Roadmap

- [x] Option hierarchy and closed-form pricing
- [x] Monte Carlo pricer
- [ ] Path recording and CSV export
- [ ] Finite difference method pricer
- [ ] Interactive plots (adjust simulation size and volatility)
- [ ] To be determined!!



# Options Library
Home to Options Library + Any math backengine for Options

## Local setup (create .vscode/settings.json — not tracked in git)

**Windows:**
{
    "cmake.configureSettings": {
        "CMAKE_TOOLCHAIN_FILE": "C:/vcpkg/scripts/buildsystems/vcpkg.cmake"
    }
}

**Mac:**
{
    "cmake.configureSettings": {
        "CMAKE_PREFIX_PATH": "/opt/homebrew"
    },
    "C_Cpp.default.configurationProvider": "ms-vscode.cmake-tools"
}

## Author

Jason Liu. [Website](https://sites.google.com/view/jasonliu/home)