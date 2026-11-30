# NVIDIA stock data visualization

An interactive D3 visualization of historical NVIDIA stock prices and trading volume. The site loads the included CSV and displays annotated charts by year.

To run locally, start a static server from this directory and open `http://localhost:8000`:

```sh
python3 -m http.server 8000
```

The page loads D3 and d3-annotation from external CDNs, so it needs an internet connection. The included CSV is historical data and is not updated automatically.

The site is also hosted at https://Adipat2003.github.io.
