# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T19:07:30.243767+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `5.66` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `2.7785` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.6436` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-2.3545` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.8322` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-1.7935` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_crypto_equity_divergence: score `-1.5877` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0171` n `13`; crypto_alt avg `-1.4827` n `240`; crypto_major avg `-2.0711` n `8`; equity avg `-0.6469` n `169`; fx avg `-0.0839` n `6`; index avg `-0.0883` n `27`; metal avg `-0.4338` n `21`; unknown avg `1.801` n `1254`
- 1h: commodity avg `-0.0374` n `13`; crypto_alt avg `-1.3623` n `240`; crypto_major avg `-1.9064` n `8`; equity avg `-0.3187` n `169`; fx avg `-0.0666` n `6`; index avg `-0.0742` n `27`; metal avg `-0.422` n `21`; unknown avg `0.8733` n `1256`
- 4h: commodity avg `-0.2948` n `13`; crypto_alt avg `-2.5988` n `240`; crypto_major avg `-2.9384` n `8`; equity avg `-1.1449` n `169`; fx avg `-0.1003` n `6`; index avg `-0.1599` n `27`; metal avg `-0.5839` n `21`; unknown avg `2.4569` n `1244`
- 24h: commodity avg `-0.2054` n `13`; crypto_alt avg `-1.5469` n `240`; crypto_major avg `1.2195` n `8`; equity avg `0.8728` n `169`; fx avg `0.0439` n `6`; index avg `-0.008` n `27`; metal avg `-0.2412` n `21`; unknown avg `0.7752` n `1077`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1306`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1093`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1021`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0988`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0807`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0747`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0745`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0741`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0692`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0674`, n `668`, weak_sample_signal
