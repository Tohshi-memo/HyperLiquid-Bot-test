# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T06:22:26.974292+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.074` n `13`; crypto_alt avg `-0.1068` n `239`; crypto_major avg `-0.1966` n `8`; equity avg `-0.189` n `168`; fx avg `0.0238` n `6`; index avg `-0.0199` n `27`; metal avg `0.0345` n `21`; unknown avg `1.0229` n `1265`
- 1h: commodity avg `0.1197` n `13`; crypto_alt avg `-0.1553` n `239`; crypto_major avg `-0.4315` n `8`; equity avg `-0.4365` n `168`; fx avg `0.012` n `6`; index avg `-0.0582` n `27`; metal avg `-0.0088` n `21`; unknown avg `17.5083` n `1243`
- 4h: commodity avg `0.3992` n `13`; crypto_alt avg `-0.1419` n `239`; crypto_major avg `-0.247` n `8`; equity avg `-0.8922` n `168`; fx avg `0.0071` n `6`; index avg `-0.085` n `27`; metal avg `0.2377` n `21`; unknown avg `1.1921` n `1227`
- 24h: commodity avg `-0.1504` n `13`; crypto_alt avg `2.3896` n `239`; crypto_major avg `1.5353` n `8`; equity avg `1.1388` n `168`; fx avg `-0.083` n `6`; index avg `0.1104` n `27`; metal avg `-0.4453` n `21`; unknown avg `49.1783` n `1041`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0918`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0805`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0496`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0496`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0469`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0421`, n `668`, weak_sample_signal
- news_risk_score -> index_forward_1h_return_pct: corr `-0.0402`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0383`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0382`, n `668`, weak_sample_signal
