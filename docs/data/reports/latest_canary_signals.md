# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T23:52:32.802025+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0299` n `13`; crypto_alt avg `-0.0561` n `240`; crypto_major avg `-0.0669` n `8`; equity avg `0.0002` n `212`; fx avg `-0.0008` n `6`; index avg `-0.0009` n `27`; metal avg `-0.0022` n `21`; unknown avg `0.4712` n `1558`
- 1h: commodity avg `0.1109` n `13`; crypto_alt avg `-0.0663` n `240`; crypto_major avg `-0.1187` n `8`; equity avg `-0.0493` n `212`; fx avg `0.008` n `6`; index avg `-0.0059` n `27`; metal avg `-0.0206` n `21`; unknown avg `0.3292` n `1526`
- 4h: commodity avg `0.2463` n `13`; crypto_alt avg `-0.1537` n `240`; crypto_major avg `0.2993` n `8`; equity avg `0.0064` n `212`; fx avg `-0.0038` n `6`; index avg `-0.0045` n `27`; metal avg `0.0035` n `21`; unknown avg `4.1182` n `1282`
- 24h: commodity avg `2.0017` n `13`; crypto_alt avg `-1.7946` n `240`; crypto_major avg `-0.7639` n `8`; equity avg `-1.3781` n `212`; fx avg `-0.0337` n `6`; index avg `-0.1791` n `27`; metal avg `-0.1638` n `21`; unknown avg `159.7331` n `1025`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2395`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1673`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1526`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1499`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1426`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.128`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1222`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1204`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1056`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1042`, n `668`, weak_sample_signal
