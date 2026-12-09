# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T16:52:25.161656+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `5.29` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0516` n `13`; crypto_alt avg `-0.1937` n `240`; crypto_major avg `-0.0456` n `8`; equity avg `-0.2028` n `169`; fx avg `-0.0013` n `6`; index avg `-0.0182` n `27`; metal avg `0.028` n `21`; unknown avg `0.7178` n `1290`
- 1h: commodity avg `-0.021` n `13`; crypto_alt avg `-0.519` n `240`; crypto_major avg `-0.6888` n `8`; equity avg `-0.6005` n `169`; fx avg `-0.0154` n `6`; index avg `-0.0582` n `27`; metal avg `-0.061` n `21`; unknown avg `1.0863` n `1252`
- 4h: commodity avg `0.0423` n `13`; crypto_alt avg `0.5446` n `240`; crypto_major avg `1.0265` n `8`; equity avg `1.7898` n `169`; fx avg `-0.0235` n `6`; index avg `0.0966` n `27`; metal avg `0.1332` n `21`; unknown avg `1.4307` n `1244`
- 24h: commodity avg `-0.2817` n `13`; crypto_alt avg `1.2943` n `240`; crypto_major avg `5.5746` n `8`; equity avg `2.4448` n `169`; fx avg `0.0958` n `6`; index avg `0.1698` n `27`; metal avg `0.3333` n `21`; unknown avg `26.2958` n `1076`

## Correlations

- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1432`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1134`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1059`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0993`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0981`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.095`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0823`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0822`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0764`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0751`, n `668`, weak_sample_signal
