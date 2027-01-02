# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T10:37:28.382392+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.83` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0352` n `13`; crypto_alt avg `0.1898` n `240`; crypto_major avg `-0.0298` n `8`; equity avg `0.0894` n `212`; fx avg `0.0024` n `6`; index avg `0.0078` n `27`; metal avg `-0.0058` n `21`; unknown avg `0.137` n `1545`
- 1h: commodity avg `0.4643` n `13`; crypto_alt avg `0.0991` n `240`; crypto_major avg `0.1872` n `8`; equity avg `0.0627` n `212`; fx avg `-0.0055` n `6`; index avg `-0.0107` n `27`; metal avg `-0.0132` n `21`; unknown avg `0.1962` n `1519`
- 4h: commodity avg `0.8206` n `13`; crypto_alt avg `-0.1324` n `240`; crypto_major avg `0.0391` n `8`; equity avg `-0.3763` n `212`; fx avg `-0.0162` n `6`; index avg `-0.0568` n `27`; metal avg `-0.0382` n `21`; unknown avg `2.369` n `1361`
- 24h: commodity avg `2.5995` n `13`; crypto_alt avg `-4.564` n `240`; crypto_major avg `-4.0849` n `8`; equity avg `-2.1418` n `212`; fx avg `-0.0359` n `6`; index avg `-0.32` n `27`; metal avg `-0.2172` n `21`; unknown avg `1.8121` n `1055`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.3069`, n `668`, moderate_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1682`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1612`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1563`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1532`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1476`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1472`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1326`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1272`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1133`, n `668`, weak_sample_signal
