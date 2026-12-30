# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T20:37:33.913770+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.014` n `13`; crypto_alt avg `0.0339` n `240`; crypto_major avg `-0.1315` n `8`; equity avg `0.1654` n `206`; fx avg `-0.004` n `6`; index avg `0.0191` n `27`; metal avg `-0.0013` n `21`; unknown avg `9.6563` n `1509`
- 1h: commodity avg `0.1479` n `13`; crypto_alt avg `0.3946` n `240`; crypto_major avg `0.3224` n `8`; equity avg `0.5162` n `206`; fx avg `-0.0048` n `6`; index avg `0.0561` n `27`; metal avg `0.0269` n `21`; unknown avg `6.5842` n `1463`
- 4h: commodity avg `0.0112` n `13`; crypto_alt avg `-1.0971` n `240`; crypto_major avg `-0.8162` n `8`; equity avg `-0.1762` n `206`; fx avg `-0.0238` n `6`; index avg `-0.0287` n `27`; metal avg `0.0148` n `21`; unknown avg `5.8154` n `1459`
- 24h: commodity avg `-0.6591` n `13`; crypto_alt avg `1.3869` n `240`; crypto_major avg `0.2112` n `8`; equity avg `-0.9417` n `206`; fx avg `-0.0838` n `6`; index avg `-0.112` n `27`; metal avg `-0.1944` n `21`; unknown avg `3.5518` n `1164`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1949`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1804`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1357`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1341`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1273`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1182`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.1126`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1011`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.0991`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `-0.0978`, n `668`, weak_sample_signal
