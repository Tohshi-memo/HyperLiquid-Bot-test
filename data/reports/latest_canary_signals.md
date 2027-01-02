# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T08:07:34.481046+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.02` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0723` n `13`; crypto_alt avg `0.2167` n `240`; crypto_major avg `0.1755` n `8`; equity avg `-0.0005` n `212`; fx avg `-0.0023` n `6`; index avg `-0.0091` n `27`; metal avg `0.0145` n `21`; unknown avg `14.8943` n `1363`
- 1h: commodity avg `0.1163` n `13`; crypto_alt avg `-0.1106` n `240`; crypto_major avg `-0.2608` n `8`; equity avg `-0.2461` n `212`; fx avg `0.0002` n `6`; index avg `-0.0364` n `27`; metal avg `-0.0017` n `21`; unknown avg `7.2945` n `1363`
- 4h: commodity avg `0.6237` n `13`; crypto_alt avg `-0.3982` n `240`; crypto_major avg `-0.6466` n `8`; equity avg `-1.0123` n `212`; fx avg `0.0099` n `6`; index avg `-0.1128` n `27`; metal avg `0.0048` n `21`; unknown avg `4.1581` n `1337`
- 24h: commodity avg `1.7332` n `13`; crypto_alt avg `-4.3868` n `240`; crypto_major avg `-3.9008` n `8`; equity avg `-2.252` n `212`; fx avg `-0.0172` n `6`; index avg `-0.3154` n `27`; metal avg `-0.1982` n `21`; unknown avg `1.6057` n `1041`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2324`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1518`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1508`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1407`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1372`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1257`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.125`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1217`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1197`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1127`, n `668`, weak_sample_signal
