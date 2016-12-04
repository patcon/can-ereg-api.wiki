### Notes

- Lob API postcard rates:
  - Developer plan: $0.70/postcard + $0.92 international = $1.62/postcard (USD)
  - Base cost goes down with higher volume
- [FedEx postcard printing rates](http://www.fedex.com/us/office/postcard-printing.html) ($80 for 250 postcards)
- probably makes sense to write an abstraction that will allow manual print management at first (FedEx API?), and allow switching to Lob API later if need be (and funds allow).
  - [`fedex` library](https://github.com/jzempel/fedex)
  - [`python-fedex` library](https://github.com/python-fedex-devs/python-fedex)
- US Gov [Level of Assurance *N*](https://gsa.github.io/ficam-arch/usecases/index/) (LOA *N*) docs