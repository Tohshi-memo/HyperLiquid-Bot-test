# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T21:22:33.684464+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0037` n `13`; crypto_alt avg `-0.0728` n `240`; crypto_major avg `0.0221` n `8`; equity avg `-0.2392` n `168`; fx avg `-0.0084` n `6`; index avg `-0.0125` n `27`; metal avg `-0.0224` n `21`; unknown avg `159.6867` n `1262`
- 1h: commodity avg `0.0279` n `13`; crypto_alt avg `-0.1916` n `240`; crypto_major avg `-0.25` n `8`; equity avg `-0.3741` n `168`; fx avg `-0.0151` n `6`; index avg `-0.0054` n `27`; metal avg `-0.0744` n `21`; unknown avg `3.9204` n `1228`
- 4h: commodity avg `0.0026` n `13`; crypto_alt avg `-0.0247` n `240`; crypto_major avg `0.1201` n `8`; equity avg `-0.1195` n `168`; fx avg `0.0157` n `6`; index avg `0.0515` n `27`; metal avg `0.0283` n `21`; unknown avg `2.0184` n `1208`
- 24h: commodity avg `1.2222` n `13`; crypto_alt avg `2.7048` n `240`; crypto_major avg `2.7803` n `8`; equity avg `2.5088` n `168`; fx avg `0.096` n `6`; index avg `0.2649` n `27`; metal avg `0.0316` n `21`; unknown avg `1.6642` n `1096`

## Correlations

- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0845`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0838`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0729`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0709`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0695`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0665`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.056`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0552`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0488`, n `668`, weak_sample_signal
