# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T07:37:26.793522+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0012` n `13`; crypto_alt avg `-0.0667` n `240`; crypto_major avg `-0.0047` n `8`; equity avg `-0.0692` n `170`; fx avg `0.0093` n `6`; index avg `-0.0105` n `27`; metal avg `-0.0161` n `21`; unknown avg `0.2473` n `1280`
- 1h: commodity avg `0.0397` n `13`; crypto_alt avg `0.0053` n `240`; crypto_major avg `0.3262` n `8`; equity avg `-0.0968` n `170`; fx avg `0.0206` n `6`; index avg `-0.0312` n `27`; metal avg `0.0033` n `21`; unknown avg `-0.1845` n `1260`
- 4h: commodity avg `-0.1212` n `13`; crypto_alt avg `0.5679` n `240`; crypto_major avg `0.6305` n `8`; equity avg `0.5364` n `170`; fx avg `-0.04` n `6`; index avg `0.0208` n `27`; metal avg `0.1909` n `21`; unknown avg `-0.5227` n `1216`
- 24h: commodity avg `0.8848` n `13`; crypto_alt avg `1.9967` n `240`; crypto_major avg `1.7515` n `8`; equity avg `3.3577` n `170`; fx avg `-0.1325` n `6`; index avg `0.2704` n `27`; metal avg `0.2597` n `21`; unknown avg `1.7044` n `1079`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1761`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0851`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0688`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0664`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0629`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0534`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0462`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0406`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0299`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0286`, n `668`, weak_sample_signal
