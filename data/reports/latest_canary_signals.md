# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T02:22:29.875598+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.44` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0001` n `13`; crypto_alt avg `0.1623` n `240`; crypto_major avg `0.132` n `8`; equity avg `0.0427` n `206`; fx avg `-0.014` n `6`; index avg `0.0084` n `27`; metal avg `-0.0248` n `21`; unknown avg `2.1576` n `1402`
- 1h: commodity avg `0.0479` n `13`; crypto_alt avg `-0.1776` n `240`; crypto_major avg `-0.3648` n `8`; equity avg `-0.0199` n `206`; fx avg `-0.0166` n `6`; index avg `0.0125` n `27`; metal avg `-0.1179` n `21`; unknown avg `2.7109` n `1376`
- 4h: commodity avg `0.0523` n `13`; crypto_alt avg `0.9478` n `240`; crypto_major avg `0.6001` n `8`; equity avg `0.1611` n `206`; fx avg `-0.0677` n `6`; index avg `0.0089` n `27`; metal avg `0.1041` n `21`; unknown avg `-0.1624` n `1356`
- 24h: commodity avg `-0.2925` n `13`; crypto_alt avg `-0.4064` n `240`; crypto_major avg `-0.2525` n `8`; equity avg `0.1019` n `206`; fx avg `0.0058` n `6`; index avg `0.0973` n `27`; metal avg `0.0277` n `21`; unknown avg `5.3757` n `938`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1219`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1184`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1112`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1088`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1047`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0996`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0987`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0976`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.092`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0917`, n `668`, weak_sample_signal
