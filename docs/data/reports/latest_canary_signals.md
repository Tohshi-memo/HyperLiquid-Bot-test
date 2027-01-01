# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T08:07:29.680513+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0047` n `13`; crypto_alt avg `-0.0132` n `240`; crypto_major avg `0.0103` n `8`; equity avg `-0.0333` n `212`; fx avg `0.0032` n `6`; index avg `-0.0081` n `27`; metal avg `-0.0014` n `21`; unknown avg `0.6167` n `1423`
- 1h: commodity avg `0.0059` n `13`; crypto_alt avg `-0.054` n `240`; crypto_major avg `0.01` n `8`; equity avg `0.0046` n `212`; fx avg `-0.0028` n `6`; index avg `-0.0016` n `27`; metal avg `-0.0042` n `21`; unknown avg `1.0587` n `1423`
- 4h: commodity avg `0.0084` n `13`; crypto_alt avg `0.357` n `240`; crypto_major avg `0.222` n `8`; equity avg `0.0455` n `212`; fx avg `-0.0191` n `6`; index avg `0.0122` n `27`; metal avg `0.0101` n `21`; unknown avg `2.5632` n `1397`
- 24h: commodity avg `0.3837` n `13`; crypto_alt avg `-1.4277` n `240`; crypto_major avg `-1.796` n `8`; equity avg `-0.5293` n `212`; fx avg `0.0439` n `6`; index avg `-0.059` n `27`; metal avg `0.1361` n `21`; unknown avg `-0.2609` n `1046`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1467`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1378`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1362`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1354`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1284`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1279`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1163`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1156`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0968`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0929`, n `668`, weak_sample_signal
