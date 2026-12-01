# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T13:22:39.798595+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0335` n `13`; crypto_alt avg `-0.3867` n `239`; crypto_major avg `-0.5798` n `8`; equity avg `-0.2965` n `168`; fx avg `-0.004` n `6`; index avg `-0.0256` n `27`; metal avg `-0.0625` n `21`; unknown avg `0.3299` n `1265`
- 1h: commodity avg `0.182` n `13`; crypto_alt avg `-0.3356` n `239`; crypto_major avg `-0.5086` n `8`; equity avg `-0.53` n `168`; fx avg `-0.0244` n `6`; index avg `-0.0407` n `27`; metal avg `-0.0724` n `21`; unknown avg `0.9897` n `1261`
- 4h: commodity avg `0.4536` n `13`; crypto_alt avg `0.0907` n `239`; crypto_major avg `0.0076` n `8`; equity avg `0.8876` n `168`; fx avg `-0.0152` n `6`; index avg `0.0607` n `27`; metal avg `0.0727` n `21`; unknown avg `159.469` n `1253`
- 24h: commodity avg `0.2463` n `13`; crypto_alt avg `2.4976` n `239`; crypto_major avg `2.3387` n `8`; equity avg `3.0043` n `168`; fx avg `0.0116` n `6`; index avg `0.2139` n `27`; metal avg `0.2138` n `21`; unknown avg `44.1178` n `1117`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0867`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0851`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0718`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0668`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0639`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0619`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0612`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0562`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0509`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0497`, n `668`, weak_sample_signal
