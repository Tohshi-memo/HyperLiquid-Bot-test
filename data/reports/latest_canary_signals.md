# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T09:22:29.154726+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0072` n `13`; crypto_alt avg `0.0753` n `240`; crypto_major avg `0.026` n `8`; equity avg `0.0267` n `169`; fx avg `-0.0048` n `6`; index avg `-0.0022` n `27`; metal avg `0.0074` n `21`; unknown avg `1.1774` n `1269`
- 1h: commodity avg `-0.022` n `13`; crypto_alt avg `0.3107` n `240`; crypto_major avg `0.0024` n `8`; equity avg `0.0248` n `169`; fx avg `0.0014` n `6`; index avg `-0.0045` n `27`; metal avg `0.0166` n `21`; unknown avg `159.1734` n `1257`
- 4h: commodity avg `-0.0059` n `13`; crypto_alt avg `0.6962` n `240`; crypto_major avg `0.0491` n `8`; equity avg `0.0302` n `169`; fx avg `0.0076` n `6`; index avg `-0.01` n `27`; metal avg `0.0182` n `21`; unknown avg `-0.1047` n `1191`
- 24h: commodity avg `0.0325` n `13`; crypto_alt avg `1.3433` n `240`; crypto_major avg `1.1251` n `8`; equity avg `0.215` n `169`; fx avg `0.0684` n `6`; index avg `-0.064` n `27`; metal avg `0.0309` n `21`; unknown avg `251.9716` n `1039`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1397`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1145`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1134`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0988`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0948`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0939`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0932`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0838`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0731`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0706`, n `668`, weak_sample_signal
