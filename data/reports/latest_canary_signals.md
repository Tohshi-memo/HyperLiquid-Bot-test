# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T07:22:47.097265+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0006` n `13`; crypto_alt avg `0.0093` n `240`; crypto_major avg `0.1166` n `8`; equity avg `0.0695` n `170`; fx avg `-0.0078` n `6`; index avg `0.006` n `27`; metal avg `0.0085` n `21`; unknown avg `-0.1482` n `1278`
- 1h: commodity avg `-0.088` n `13`; crypto_alt avg `0.2395` n `240`; crypto_major avg `0.4768` n `8`; equity avg `0.0696` n `170`; fx avg `-0.0063` n `6`; index avg `-0.0079` n `27`; metal avg `0.0682` n `21`; unknown avg `0.0329` n `1258`
- 4h: commodity avg `-0.1736` n `13`; crypto_alt avg `0.8233` n `240`; crypto_major avg `0.8281` n `8`; equity avg `0.5468` n `170`; fx avg `-0.0476` n `6`; index avg `0.0212` n `27`; metal avg `0.1518` n `21`; unknown avg `0.1776` n `1210`
- 24h: commodity avg `0.895` n `13`; crypto_alt avg `2.2119` n `240`; crypto_major avg `1.8345` n `8`; equity avg `3.4889` n `170`; fx avg `-0.1628` n `6`; index avg `0.3094` n `27`; metal avg `0.3609` n `21`; unknown avg `1.9953` n `1077`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1751`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0858`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0705`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.069`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0651`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.056`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0461`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0405`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0301`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0288`, n `668`, weak_sample_signal
