# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T11:22:30.456772+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0339` n `13`; crypto_alt avg `0.0546` n `240`; crypto_major avg `0.1252` n `8`; equity avg `0.034` n `168`; fx avg `0.0203` n `6`; index avg `-0.0039` n `27`; metal avg `0.0243` n `21`; unknown avg `4.5824` n `1267`
- 1h: commodity avg `-0.062` n `13`; crypto_alt avg `0.2126` n `240`; crypto_major avg `0.2409` n `8`; equity avg `0.1805` n `168`; fx avg `0.0171` n `6`; index avg `0.0108` n `27`; metal avg `0.0968` n `21`; unknown avg `11.0255` n `1213`
- 4h: commodity avg `0.1626` n `13`; crypto_alt avg `0.2146` n `240`; crypto_major avg `-0.1374` n `8`; equity avg `-0.016` n `168`; fx avg `0.0964` n `6`; index avg `-0.0072` n `27`; metal avg `0.2167` n `21`; unknown avg `5.2184` n `1189`
- 24h: commodity avg `1.2668` n `13`; crypto_alt avg `-1.161` n `240`; crypto_major avg `-1.8861` n `8`; equity avg `-1.1095` n `168`; fx avg `0.0427` n `6`; index avg `-0.0734` n `27`; metal avg `-0.1927` n `21`; unknown avg `4.0114` n `1098`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1036`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0735`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.07`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0656`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0653`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0633`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0603`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0522`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0507`, n `668`, weak_sample_signal
