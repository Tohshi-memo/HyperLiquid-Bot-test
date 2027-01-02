# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T20:22:28.218292+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.93` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.018` n `13`; crypto_alt avg `-0.2084` n `240`; crypto_major avg `-0.1553` n `8`; equity avg `-0.0139` n `212`; fx avg `-0.0034` n `6`; index avg `-0.0033` n `27`; metal avg `-0.0016` n `21`; unknown avg `38.638` n `1560`
- 1h: commodity avg `0.0924` n `13`; crypto_alt avg `-0.0566` n `240`; crypto_major avg `0.082` n `8`; equity avg `0.0616` n `212`; fx avg `-0.0047` n `6`; index avg `0.0125` n `27`; metal avg `0.0108` n `21`; unknown avg `162.4476` n `1510`
- 4h: commodity avg `-0.1338` n `13`; crypto_alt avg `0.8028` n `240`; crypto_major avg `0.9123` n `8`; equity avg `0.3336` n `212`; fx avg `-0.0051` n `6`; index avg `0.0413` n `27`; metal avg `0.0272` n `21`; unknown avg `17.4948` n `1438`
- 24h: commodity avg `2.3155` n `13`; crypto_alt avg `-4.2496` n `240`; crypto_major avg `-3.8451` n `8`; equity avg `-2.1106` n `212`; fx avg `-0.0626` n `6`; index avg `-0.3014` n `27`; metal avg `-0.2304` n `21`; unknown avg `159.0222` n `1037`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2334`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1731`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1523`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1439`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1419`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.126`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1244`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1187`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1046`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1033`, n `668`, weak_sample_signal
