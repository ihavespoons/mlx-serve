# mlx-serve wheels

Prebuilt wheels of [Prism ML's MLX fork](https://github.com/PrismML-Eng/mlx)
(`prism` branch) for Apple Silicon, published as release assets. Consumed by
the `mlx-serve` installer, which needs these kernels to run Bonsai 1/2-bit
models without building MLX from source (which requires full Xcode).

Wheels are Python-minor-version specific (see the `cpXYZ` tag in the
filename) and target macOS 14+.
