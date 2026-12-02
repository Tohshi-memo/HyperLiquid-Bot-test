# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T20:37:27.321745+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0393` n `13`; crypto_alt avg `0.1804` n `240`; crypto_major avg `-0.0042` n `8`; equity avg `-0.1188` n `168`; fx avg `0.0063` n `6`; index avg `-0.0099` n `27`; metal avg `0.015` n `21`; unknown avg `10.2867` n `1265`
- 1h: commodity avg `-0.1017` n `13`; crypto_alt avg `0.2372` n `240`; crypto_major avg `-0.0782` n `8`; equity avg `0.0283` n `168`; fx avg `0.0063` n `6`; index avg `0.009` n `27`; metal avg `0.0319` n `21`; unknown avg `19.4476` n `1253`
- 4h: commodity avg `0.0272` n `13`; crypto_alt avg `0.3868` n `240`; crypto_major avg `0.5767` n `8`; equity avg `1.0269` n `168`; fx avg `-0.0193` n `6`; index avg `0.0809` n `27`; metal avg `0.2198` n `21`; unknown avg `159.0941` n `1227`
- 24h: commodity avg `0.1033` n `13`; crypto_alt avg `-0.6804` n `240`; crypto_major avg `-0.9535` n `8`; equity avg `-0.2166` n `168`; fx avg `-0.0644` n `6`; index avg `-0.0228` n `27`; metal avg `0.7778` n `21`; unknown avg `176.6656` n `1098`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0811`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0786`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0743`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0637`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0597`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0566`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0547`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0522`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0513`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0513`, n `668`, weak_sample_signal
