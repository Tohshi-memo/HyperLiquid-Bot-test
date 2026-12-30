# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T07:22:33.113112+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0929` n `13`; crypto_alt avg `0.0864` n `240`; crypto_major avg `-0.073` n `8`; equity avg `0.0454` n `206`; fx avg `-0.0023` n `6`; index avg `0.0104` n `27`; metal avg `-0.0166` n `21`; unknown avg `0.5402` n `1506`
- 1h: commodity avg `0.0732` n `13`; crypto_alt avg `-0.2166` n `240`; crypto_major avg `-0.5523` n `8`; equity avg `-0.2388` n `206`; fx avg `-0.0237` n `6`; index avg `-0.027` n `27`; metal avg `-0.0741` n `21`; unknown avg `1.0685` n `1474`
- 4h: commodity avg `-0.2579` n `13`; crypto_alt avg `1.0797` n `240`; crypto_major avg `0.5393` n `8`; equity avg `0.1081` n `206`; fx avg `-0.0971` n `6`; index avg `0.0142` n `27`; metal avg `0.1329` n `21`; unknown avg `1.1786` n `1424`
- 24h: commodity avg `-0.8657` n `13`; crypto_alt avg `0.6322` n `240`; crypto_major avg `-1.2685` n `8`; equity avg `-1.3528` n `206`; fx avg `-0.1327` n `6`; index avg `-0.0855` n `27`; metal avg `-0.4859` n `21`; unknown avg `1.3093` n `1076`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1606`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1482`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1408`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.133`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1056`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0977`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0888`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0881`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.087`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0864`, n `668`, weak_sample_signal
