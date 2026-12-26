# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T09:52:34.409449+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0101` n `13`; crypto_alt avg `-0.1677` n `240`; crypto_major avg `-0.359` n `8`; equity avg `-0.0555` n `198`; fx avg `-0.0017` n `6`; index avg `-0.0029` n `27`; metal avg `-0.0046` n `21`; unknown avg `8.5328` n `1374`
- 1h: commodity avg `-0.0043` n `13`; crypto_alt avg `-0.2208` n `240`; crypto_major avg `-0.2843` n `8`; equity avg `-0.0357` n `198`; fx avg `-0.0078` n `6`; index avg `0.0015` n `27`; metal avg `0.0003` n `21`; unknown avg `10.0883` n `1348`
- 4h: commodity avg `-0.0562` n `13`; crypto_alt avg `-0.4472` n `240`; crypto_major avg `-0.0807` n `8`; equity avg `0.0111` n `198`; fx avg `-0.0042` n `6`; index avg `-0.0018` n `27`; metal avg `0.0116` n `21`; unknown avg `6.4865` n `1260`
- 24h: commodity avg `0.0671` n `13`; crypto_alt avg `-1.661` n `240`; crypto_major avg `-2.2582` n `8`; equity avg `-0.1977` n `198`; fx avg `-0.0065` n `6`; index avg `-0.009` n `27`; metal avg `0.0293` n `21`; unknown avg `7.4966` n `1042`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1176`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0907`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0893`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0866`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0838`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0812`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0737`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0713`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0698`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0659`, n `668`, weak_sample_signal
