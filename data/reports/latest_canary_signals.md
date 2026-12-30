# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T01:52:32.113207+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.016` n `13`; crypto_alt avg `-0.1148` n `240`; crypto_major avg `-0.0791` n `8`; equity avg `-0.0147` n `206`; fx avg `0.0131` n `6`; index avg `-0.0021` n `27`; metal avg `0.0423` n `21`; unknown avg `1.8515` n `1508`
- 1h: commodity avg `-0.0946` n `13`; crypto_alt avg `-0.1086` n `240`; crypto_major avg `0.0388` n `8`; equity avg `0.2829` n `206`; fx avg `0.0368` n `6`; index avg `0.0204` n `27`; metal avg `0.0072` n `21`; unknown avg `1.9685` n `1482`
- 4h: commodity avg `-0.0895` n `13`; crypto_alt avg `0.178` n `240`; crypto_major avg `0.3099` n `8`; equity avg `0.2836` n `206`; fx avg `0.0576` n `6`; index avg `0.0564` n `27`; metal avg `0.0312` n `21`; unknown avg `1.6056` n `1410`
- 24h: commodity avg `-0.5128` n `13`; crypto_alt avg `-0.4474` n `240`; crypto_major avg `-2.0283` n `8`; equity avg `-1.1905` n `206`; fx avg `-0.1015` n `6`; index avg `-0.054` n `27`; metal avg `-0.3489` n `21`; unknown avg `0.9332` n `1094`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1582`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1369`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1306`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1154`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1003`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0882`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.0858`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0847`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0827`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0819`, n `668`, weak_sample_signal
