# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T07:07:25.771603+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.0` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0574` n `13`; crypto_alt avg `0.0862` n `240`; crypto_major avg `0.0944` n `8`; equity avg `-0.0644` n `212`; fx avg `0.0004` n `6`; index avg `-0.0063` n `27`; metal avg `0.0028` n `21`; unknown avg `0.585` n `1477`
- 1h: commodity avg `-0.0842` n `13`; crypto_alt avg `-0.1191` n `240`; crypto_major avg `-0.0` n `8`; equity avg `-0.2402` n `212`; fx avg `0.0028` n `6`; index avg `-0.0247` n `27`; metal avg `0.0187` n `21`; unknown avg `5.1364` n `1475`
- 4h: commodity avg `0.4639` n `13`; crypto_alt avg `-0.6646` n `240`; crypto_major avg `-0.5456` n `8`; equity avg `-0.9031` n `212`; fx avg `0.0089` n `6`; index avg `-0.0988` n `27`; metal avg `0.0107` n `21`; unknown avg `3.2226` n `1429`
- 24h: commodity avg `1.6166` n `13`; crypto_alt avg `-4.3258` n `240`; crypto_major avg `-3.6386` n `8`; equity avg `-2.0107` n `212`; fx avg `-0.0202` n `6`; index avg `-0.2811` n `27`; metal avg `-0.2007` n `21`; unknown avg `2.2796` n `1109`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2369`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1514`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1429`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1403`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.13`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1279`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1258`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1211`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.121`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1168`, n `668`, weak_sample_signal
