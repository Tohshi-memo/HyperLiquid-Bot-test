# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T22:22:37.691259+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0043` n `13`; crypto_alt avg `0.0797` n `240`; crypto_major avg `0.0707` n `8`; equity avg `-0.0089` n `168`; fx avg `0.0167` n `6`; index avg `-0.0024` n `27`; metal avg `0.0021` n `21`; unknown avg `159.0119` n `1257`
- 1h: commodity avg `0.0023` n `13`; crypto_alt avg `0.0502` n `240`; crypto_major avg `-0.3031` n `8`; equity avg `0.0312` n `168`; fx avg `0.0065` n `6`; index avg `0.0108` n `27`; metal avg `0.0179` n `21`; unknown avg `190.4035` n `1247`
- 4h: commodity avg `0.1431` n `13`; crypto_alt avg `0.0354` n `240`; crypto_major avg `-0.2359` n `8`; equity avg `-0.4391` n `168`; fx avg `-0.0093` n `6`; index avg `-0.0532` n `27`; metal avg `-0.0028` n `21`; unknown avg `203.896` n `1153`
- 24h: commodity avg `0.1866` n `13`; crypto_alt avg `-0.5885` n `240`; crypto_major avg `-1.2417` n `8`; equity avg `0.0084` n `168`; fx avg `-0.0698` n `6`; index avg `-0.0257` n `27`; metal avg `0.7938` n `21`; unknown avg `163.6721` n `1054`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0782`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.077`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0751`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0632`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0598`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0572`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0557`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0522`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.05`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0458`, n `668`, weak_sample_signal
