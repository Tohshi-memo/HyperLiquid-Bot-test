# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T21:07:28.780553+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.003` n `13`; crypto_alt avg `0.0217` n `240`; crypto_major avg `0.1155` n `8`; equity avg `0.2606` n `169`; fx avg `-0.0078` n `6`; index avg `0.016` n `27`; metal avg `0.0405` n `21`; unknown avg `0.3689` n `1219`
- 1h: commodity avg `0.0045` n `13`; crypto_alt avg `0.1117` n `240`; crypto_major avg `0.1982` n `8`; equity avg `0.2218` n `169`; fx avg `-0.0066` n `6`; index avg `0.0161` n `27`; metal avg `0.0214` n `21`; unknown avg `24.1285` n `1219`
- 4h: commodity avg `-0.1316` n `13`; crypto_alt avg `-0.1958` n `240`; crypto_major avg `-0.1618` n `8`; equity avg `-0.4627` n `169`; fx avg `-0.0145` n `6`; index avg `-0.0601` n `27`; metal avg `0.0514` n `21`; unknown avg `17.1035` n `1197`
- 24h: commodity avg `-1.3849` n `13`; crypto_alt avg `-0.3402` n `240`; crypto_major avg `-1.6801` n `8`; equity avg `0.4526` n `169`; fx avg `-0.0785` n `6`; index avg `0.0676` n `27`; metal avg `0.129` n `21`; unknown avg `219.5281` n `972`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1811`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1248`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1187`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1085`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1075`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.107`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1059`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0901`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.09`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0841`, n `668`, weak_sample_signal
