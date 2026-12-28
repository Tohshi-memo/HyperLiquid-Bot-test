# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T18:07:44.008608+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.93` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0864` n `13`; crypto_alt avg `0.1686` n `240`; crypto_major avg `0.0911` n `8`; equity avg `0.1163` n `206`; fx avg `0.005` n `6`; index avg `0.0086` n `27`; metal avg `0.0106` n `21`; unknown avg `0.1847` n `1350`
- 1h: commodity avg `0.1257` n `13`; crypto_alt avg `0.1085` n `240`; crypto_major avg `-0.0683` n `8`; equity avg `-0.066` n `206`; fx avg `0.0059` n `6`; index avg `-0.0101` n `27`; metal avg `-0.0411` n `21`; unknown avg `-0.2867` n `1346`
- 4h: commodity avg `-0.3847` n `13`; crypto_alt avg `-0.4632` n `240`; crypto_major avg `-0.1601` n `8`; equity avg `0.2904` n `206`; fx avg `-0.029` n `6`; index avg `0.0372` n `27`; metal avg `-0.1447` n `21`; unknown avg `30.22` n `1298`
- 24h: commodity avg `-0.8396` n `13`; crypto_alt avg `-3.9446` n `240`; crypto_major avg `-3.1972` n `8`; equity avg `-1.7151` n `206`; fx avg `0.0633` n `6`; index avg `-0.0898` n `27`; metal avg `-0.5496` n `21`; unknown avg `15.6883` n `987`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1609`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1259`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1248`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1209`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.113`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1051`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.105`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1006`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0955`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0927`, n `668`, weak_sample_signal
