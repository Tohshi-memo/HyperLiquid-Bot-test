# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T22:22:44.239139+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0212` n `13`; crypto_alt avg `-0.1116` n `240`; crypto_major avg `-0.3066` n `8`; equity avg `-0.0176` n `170`; fx avg `0.0044` n `6`; index avg `0.0011` n `27`; metal avg `-0.0125` n `21`; unknown avg `0.6472` n `1279`
- 1h: commodity avg `-0.0339` n `13`; crypto_alt avg `0.6365` n `240`; crypto_major avg `0.8088` n `8`; equity avg `-0.0935` n `170`; fx avg `0.0533` n `6`; index avg `-0.02` n `27`; metal avg `0.0618` n `21`; unknown avg `8.1661` n `1253`
- 4h: commodity avg `-0.056` n `13`; crypto_alt avg `0.3766` n `240`; crypto_major avg `0.4913` n `8`; equity avg `0.4966` n `170`; fx avg `0.042` n `6`; index avg `-0.0161` n `27`; metal avg `-0.0029` n `21`; unknown avg `11.5069` n `1063`
- 24h: commodity avg `-0.0726` n `13`; crypto_alt avg `1.1068` n `240`; crypto_major avg `1.4921` n `8`; equity avg `2.2132` n `170`; fx avg `-0.0124` n `6`; index avg `0.1075` n `27`; metal avg `-0.1511` n `21`; unknown avg `10.224` n `963`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1197`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0959`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.084`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0827`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0819`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0765`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.075`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0714`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0706`, n `668`, weak_sample_signal
