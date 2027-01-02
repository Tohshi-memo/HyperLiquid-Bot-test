# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T10:07:29.136041+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.83` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.2182` n `13`; crypto_alt avg `-0.121` n `240`; crypto_major avg `-0.078` n `8`; equity avg `-0.0845` n `212`; fx avg `-0.0024` n `6`; index avg `-0.0236` n `27`; metal avg `-0.017` n `21`; unknown avg `9.5483` n `1523`
- 1h: commodity avg `0.4001` n `13`; crypto_alt avg `-0.2876` n `240`; crypto_major avg `-0.1901` n `8`; equity avg `-0.0652` n `212`; fx avg `-0.0107` n `6`; index avg `-0.0162` n `27`; metal avg `-0.0101` n `21`; unknown avg `210.2739` n `1525`
- 4h: commodity avg `0.685` n `13`; crypto_alt avg `-0.4392` n `240`; crypto_major avg `-0.2303` n `8`; equity avg `-0.594` n `212`; fx avg `-0.0153` n `6`; index avg `-0.0871` n `27`; metal avg `-0.0088` n `21`; unknown avg `4.095` n `1359`
- 24h: commodity avg `2.4531` n `13`; crypto_alt avg `-4.6561` n `240`; crypto_major avg `-4.4295` n `8`; equity avg `-2.3153` n `212`; fx avg `-0.0382` n `6`; index avg `-0.3399` n `27`; metal avg `-0.2273` n `21`; unknown avg `1.8589` n `1057`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2817`, n `668`, moderate_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1523`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1522`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1502`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1463`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.144`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1325`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1276`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1268`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1129`, n `668`, weak_sample_signal
